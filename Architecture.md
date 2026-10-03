# Architecture

Atlas has three layers: a host layer that owns the embedded server and the game thread, an
xUnit adapter that discovers and schedules scenarios, and a bridge mod that hands the live
game API from inside the server out to the host. Two runners drive the adapter: VSTest under
`dotnet test`, and the `atlas` CLI.

Throughout this wiki, **engine** means Vintage Story and nothing else. The Atlas layer that
boots it is the **host**. See [[Glossary]] for the rest of the vocabulary.

This page condenses the design spec and feasibility spike that shaped Atlas; both live
in-repo under `docs/specs/` and `docs/feasibility-spike.md` for the full engineering
rationale.

## Layers

```mermaid
flowchart TB
    Runner["VSTest (dotnet test)"]
    Cli["Atlas.Cli (the atlas CLI)<br/>hosts an in-process xunit runner,<br/>one worker subprocess per class<br/>under --parallel"]
    Adapter["Atlas.XUnit (adapter)<br/>discovers [AtlasScenario], maps class attributes<br/>to a host recipe, resolves world isolation,<br/>posts scenario delegates onto the game thread"]
    Host["Atlas / Internal (host layer)<br/>owns the game thread, the tick pump,<br/>mod staging, the scheduler, the watchdog"]
    Bridge["AtlasBridge (bridge)<br/>ModSystem loaded by the embedded server,<br/>captures ICoreServerAPI, hands it to the<br/>host, drives Ticks/Until"]
    Server["Vintage Story ServerMain<br/>(embedded, isDedicatedServer: false)"]

    Runner --> Adapter
    Cli --> Adapter
    Adapter --> Host --> Bridge --> Server
```

`Atlas` (the host layer) does not depend on xUnit: bootstrap, mod staging, the scheduler and
the bridge rendezvous are runner-agnostic. The `atlas` CLI is what that buys. It ships as
its own dotnet tool (`Pixnop.Atlas.Cli`), drives the same adapter through an in-process
xunit runner instead of VSTest, and carries no copy of the harness: it resolves `Atlas`,
`Atlas.XUnit` and `AtlasBridge` out of the scenario assembly's own output directory at run
time, so the assembly's versions are the ones that run. Test authors only ever reference
`Atlas.XUnit`. See [[CLI]].

## One live server per process

Vintage Story's embedding path relies on process-wide statics (`ServerMain.Logger`,
`GamePaths.DataPath`, `RuntimeEnv.ServerMainThreadId`, the global `TyronThreadPool.Inst`).
The feasibility spike proved sequential reuse is safe: many server lifecycles, one after
another, in the same process. Running two servers *concurrently* in one process is not
supported and is not attempted. This is why parallelism is multi-process: `atlas run
--parallel` orchestrates one worker subprocess per scenario class, each booting its own
server, while scenarios within a class stay sequential. Under `dotnet test` the whole run
stays sequential, which is what `[assembly: CollectionBehavior(DisableTestParallelization =
true)]` is for.

## The game thread and the pump

Vintage Story expects a single thread to drive the server loop: whichever thread calls
`Launch()` becomes `RuntimeEnv.ServerMainThreadId`, and after that every `Process()` call
must come from that same thread. Atlas dedicates one thread per server instance to this role:

1. Redirect `APP_CONTEXT_BASE_DIRECTORY` to the Vintage Story install and hook
   `AssemblyResolve` (install, install/Lib, install/Mods), so asset and library probing
   resolve correctly even though the host process is not the game executable.
2. Stage the mod(s) under test into a scratch `TestMods` folder (see [[Mod Staging]]), and
   `AtlasBridge.dll` alone into a separate `BridgeMod` folder next to it.
3. Boot `ServerMain` with `isDedicatedServer: false` (no socket is ever opened) against a
   scratch data path, call `PreLaunch()` then `Launch()`.
4. Pump: call `Process()`, drain the scheduler's queue, repeat, until shutdown or a fatal
   error.

Because the game thread also drains the scheduler queue between `Process()` calls, scenario
code that runs on that queue has full, race-free access to the game API without any
additional locking.

## GameThreadScheduler

A custom `SynchronizationContext` installed on the game thread. The xUnit adapter posts each
scenario delegate into its queue and awaits completion; every `await` continuation inside a
scenario body returns to that same queue. Scenario code therefore never leaves the game
thread. `World.Ticks(n)` and `World.Until(...)` are continuations resumed by the bridge's
tick listener, not by the .NET thread pool. The scheduler itself is engine-agnostic and is
unit-tested against a fake pump, with no Vintage Story install required.

This is also why scenario bodies must never call `ConfigureAwait(false)`: doing so detaches
the continuation from the game thread's queue and breaks the thread-pinning guarantee. See
[[Writing Scenarios]] for the full rule.

## AtlasBridge and the AppDomain-slot rendezvous

A minimal server-side `ModSystem` shipped inside Atlas. `ServerMain.api` is internal, so a
mod loaded by the game's own ModLoader is the only way to reach `ICoreServerAPI` from
outside the server; the bridge captures it in `StartServerSide` and also registers the tick
listener that feeds `Ticks` and `Until`. It doubles as the natural place to host anything
Atlas needs to inject into the running server.

The host stages `AtlasBridge.dll` alone, into a `BridgeMod` folder under the scratch data
path, never alongside the mod under test. The bridge ships in the consumer's bin directory,
which is full of non-mod dlls (test framework, mocking libraries and the rest); pointing the
ModLoader at that directory to reach the bridge would make the game scan all of them, so the
host copies it out to a folder of its own.

That isolation has a consequence: the ModLoader loads its own copy of the file out of
`BridgeMod/`, so the mod's assembly instance is not the one the host references through its
project reference. The two share no statics, and a value the bridge writes into a static
field is never observed on the host side. They meet through AppDomain data slots instead.

1. `BridgeRendezvous.Reset()` runs before every boot. It replaces the
   `TaskCompletionSource` behind `ApiReady`, clears `TickFired`, and installs two delegates:
   an `Action<object>` under the key `atlas.bridge.publishApi`, and an `Action` under
   `atlas.bridge.onTick`.
2. `BridgeModSystem.StartServerSide` reads those two slots. It never mentions
   `BridgeRendezvous`. It registers a game tick listener that invokes the `onTick` delegate,
   then passes the live API to the `publishApi` delegate.
3. The `publishApi` delegate casts back to `ICoreServerAPI` and completes `ApiReady`.

Nothing in the handoff carries an Atlas assembly identity: `Action` and `Action<T>` are
framework types, and the API crosses typed as `object`. The cast on the far side is safe
because `VintagestoryAPI.dll` is loaded once, from the game install, and shared by both
sides. No IPC, no sockets, no serialization.

One consequence reaches all the way up to the registry. `Reset` is process-wide, so a second
boot severs the first host's tick feed: the earlier host keeps pumping but never ticks
again, and every tick wait on it would hang forever. Each host therefore records the
`ApiReady` task its own boot created, and `ServerHost.IsSuperseded` is a reference
comparison against the current one. `HostRegistry` checks it before handing a cached host
back.

## World lifecycle and host ownership

- One scenario class equals one server, one fresh world, one scratch data path. Scenarios in
  a class run sequentially against that world.
- **That lifetime is not an xUnit class fixture.** Atlas uses none, anywhere. `HostRegistry`
  is a static registry that owns the single live host of the process and records which
  scenario class currently owns it; the adapter asks it for a host before every scenario,
  and it boots, reuses or replaces one on three rules:
  - A second host requested while another request is in flight throws `AtlasSetupException`,
    naming the missing `[assembly: CollectionBehavior(DisableTestParallelization = true)]`
    declaration. The registry enforces the declaration rather than trusting it.
  - A class marked dead (a crash, a scenario abandoned after a watchdog timeout, or, since
    0.16.1, a first boot that failed) never gets another host, so its remaining scenarios fail
    fast instead of cascading into timeouts or into one identical failed boot each. Dead
    classes are recorded by type, and the record outlives any host.
  - A cached host that a later `ServerHost` boot superseded is disposed and rebooted instead
    of handed back, even for its own class: the boot's rendezvous reset severed its tick
    feed, so every tick wait on it would hang.
- Three per-scenario opt-outs occupy the same lifecycle slot, before the scenario body runs
  and mutually exclusive with each other. `FreshWorld` recycles the host: new server, new
  world, new scratch path. `RollbackWorld` restores the class world to a snapshot, captured
  lazily at the class's first rollback request, without rebooting. `RestartWorld` shuts the
  host down gracefully and boots a replacement against the save the shutdown persisted. See
  [[Writing Scenarios]] for what each one covers.
- Cross-class isolation is total: fresh server, fresh world, fresh scratch path every time. A
  class that ended green has its scratch directory swept when its host is released (at the next
  hand-off, or at process exit for the last class); a red one keeps it, for the
  `server-main.log` inside. A host built outside the registry sweeps its own scratch at a clean
  dispose. See [[Troubleshooting]], including the note on `dotnet test` and the last class.

## Crash and watchdog error paths

- **Scenario timeout**: an off-thread `Watchdog` races the scenario task against
  `TimeoutMs`. If the watchdog wins, `ScenarioTimeoutException` is thrown and `HostRegistry`
  marks the class host dead, since the game thread may still be running the abandoned
  scenario with no safe way to reclaim it.
- **Server crash mid-scenario**: the exception is captured on the game thread and rethrown
  inside the owning xUnit test; `HostRegistry.MarkDead` marks the class host dead so
  remaining scenarios in the class fail fast with a clear message instead of cascading into
  opaque timeouts.
- **Engine-initiated shutdown**: when the engine stops itself (its reaction to an unhandled
  exception in one of its server threads), `ServerMain.Process()` becomes a silent sleep
  loop. Since 0.9.0 the pump watches the engine's public `stopped` flag and records a stop
  Atlas did not request as a host crash: pending tick waiters are faulted with the real
  cause and the scenario fails promptly with `ServerCrashedException` pointing at the
  server's own logs (`server-main.log` in the scratch data path, where the engine keeps the
  stop reason and the failing thread's stack), instead of spinning until the watchdog turns
  the crash into a timeout. Atlas's own stop paths are unaffected: they cancel the pump
  before ever calling the engine's `Stop`.
- **Mod load failure**: the host boot fails with `AtlasSetupException`, carrying the mod
  loader's own report, instead of a downstream timeout. Like any failure of a class's first
  boot (a strict boot diagnostics failure included), it marks the class dead: the first
  scenario sees the boot's exception, the others fail at once with `ServerCrashedException`
  repeating it, and one boot's scratch folder is kept. See [[Boot Diagnostics]].
- **Concurrent host request**: `HostRegistry.GetOrCreateAsync` throws `AtlasSetupException` if
  a second host is requested while one is already in flight, which should only happen if
  `[assembly: CollectionBehavior(DisableTestParallelization = true)]` is missing.
- **Diagnostics**: server logs land in the scenario's scratch data path.

```mermaid
flowchart TD
    A["Scenario running"] -->|watchdog TimeoutMs elapses| B["ScenarioTimeoutException<br/>HostRegistry.MarkDead"]
    A -->|server crashes on game thread| C["ServerCrashedException<br/>HostRegistry.MarkDead"]
    A -->|mod load fails during the host boot| D["AtlasSetupException<br/>(ModLoader report)"]
    B --> E["Later scenarios in the class<br/>fail fast, host not reused"]
    C --> E
```

## Patterns in use

The recurring shapes in the code, named here so a second contributor can recognize them
instead of rediscovering them. A pattern earns its place in Atlas only if it removes
duplication, isolates an axis that really varies, or opens a seam that is otherwise hard to
test.

- **Adapter with feature detection**, over the engine-version axis. Probe the loaded engine
  for the shape it has instead of switching on its version number, so forks and unreleased
  builds work whenever their members do. `Atlas/Internal/Bootstrap/EngineCompat.cs`: the
  `Lazy` handles, `ValidateAtBoot`, and the floor check that deliberately lets unrecognized
  version schemes through. See [ADR 0003](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0003-engine-compatibility-by-shape-probing.md).
- **Humble Object**, a pure decision core behind a thin IO shell. Put the branches somewhere
  that needs neither disk nor a booted server, so they can be tested in milliseconds.
  `EngineStaging`/`EngineStager`, `AssetsBuildSignal`/`ServerAssetsBuildProbe`,
  `SimulationTickSignal`/`EntitySimulationTickCounter`, `ScratchRetention`/`ScratchCleanup`,
  `WorldIsolationResolver`/`AtlasTestInvoker`, `StagePathResolution`/`StageRunner`,
  `WorkerRunSession`/`WorkerRunner`, `TrxDiff`/the two diff reports. This is why the pure
  suite outnumbers the engine suite five to one. See
  [ADR 0005](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0005-pure-decision-core-thin-io-shell.md).
- **Delegate-injected loops and probes.** Pass the slow or stateful dependency in as a
  delegate, so a bound and its give-up path are exercised without time or disk.
  `RunnerDisposal.DisposeWhenIdle` takes its sleep, `ScratchCleanup.TryDelete` takes its
  delete and probe, `FixtureOutput.Validate` and `ScenarioAssemblyResolver.ResolvePath` take
  a `Func<string, bool> fileExists`.
- **Factory Method as a fault-injection seam.** One settable factory lets a test substitute
  a failing collaborator without an interface hierarchy. `ServerHost.WorldSnapshotFactory`
  over `IWorldSnapshot`, the only interface in `Atlas.Internal`; the fake is its second
  implementation.
- **Outcome objects instead of exceptions on expected paths.** Return what happened and why,
  so a degrade is visible without being fatal. `RollbackAttempt`, `RollbackOutcome`,
  `RecycleOutcome`, `RestartOutcome`, `EngineStager.Outcome`, `StageFileResult`,
  `CliParseResult`, with `RollbackDegrade.Classify`/`Describe` as the single wording source.
  See [ADR 0006](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0006-outcome-objects-on-expected-degrade-paths.md).
- **Registry with a gate, plus ledgers keyed by scenario class.** One owner for a resource
  the process can only have one of, and one place per fact about a class. `HostRegistry` and
  its exclusive gate, `IsolationLedger`, `ScratchLedger`, `IsolationSummarySink`. Static
  because the engine is process-wide. See
  [ADR 0002](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0002-one-live-host-per-process.md).
- **Memento.** Capture once, restore many times, so a clean world costs a restore instead of
  a boot. `WorldSnapshot`, `PlayerRollbackState` per player, and `TreeRestore.ApplyInPlace`
  as an identity-preserving merge for mods holding references into a live tree.
- **Observer over the engine bus, with a versioned payload.** Let participating mods react
  without referencing Atlas: the payload is a `TreeAttribute` whose first field is its
  version, and the contract is VintagestoryAPI types only. `RollbackHooks.PayloadVersion`,
  `ClientObservations`, `KickedPlayerCleanup` on `PlayerDisconnect`.
- **Rendezvous through AppDomain data slots**, across an assembly-identity boundary. Hand
  framework-typed delegates through a named slot when the two sides cannot share a static.
  `BridgeRendezvous.Reset` and `BridgeModSystem.StartServerSide`, as described above. See
  [ADR 0004](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0004-bridge-rendezvous-through-appdomain-slots.md).
- **Reactor on the game thread.** Everything that waits does so as a continuation the pump
  resumes, never as a blocking wait on the game thread. `GameThreadScheduler` as a
  `SynchronizationContext`, `TickSource`'s waiter list with `RaiseTick` and `FailAll`, and
  the `Watchdog` racing the scenario with `Task.WhenAny` from off the thread.
- **Template Method through the xUnit extensibility chain**, one hook per class.
  `AtlasScenarioDiscoverer`, `AtlasTestCase`, `AtlasTestCaseRunner`, `AtlasTestRunner`,
  `AtlasTestInvoker`, each with a `Theory` twin. Atlas keeps xUnit's own vocabulary ("test")
  at that boundary and uses "scenario" above it.
- **Module initializers as the earliest hook**, each with its race written down.
  `GameEnvironment.TryRegisterResolveHookEarly` and
  `EngineStagingBootstrap.TryStageAtDiscovery` both have to run before anything touches an
  engine type.
- **Versioned wire contracts**, version field first, additive only. `WorkerEvent` (`v: 1`),
  `DiffJsonReport.Version`, `RollbackHooks.PayloadVersion`. A consumer can dispatch and
  reject an unknown version before reading any payload field.
- **Reflection-by-name seams pinned by unit tests on both ends.** `FixtureHarvest` and
  `IsolationSummaryHook` reach `HostRegistry.ShutDownAndHarvestSavePathAsync` and
  `IsolationSummarySink.Install` by name, because the CLI ships no harness copy. Under
  review: see [ADR 0007](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0007-cli-carries-no-harness-copy.md).
- **Deliberate escape hatches in the public surface.** `IWorldSession.Api`,
  `CommandResult.Raw`, `ITestPlayer.Entity` and `.Player` hand out the engine's own objects
  for anything Atlas does not wrap. `Atlas.Api` never references `Atlas.Internal`.

## Decision records

The decisions above are recorded one per file under
[`docs/adr/`](https://github.com/Pixnop/Atlas/blob/main/docs/adr/README.md) in the
repository, each citing the code that embodies it:

| Record | Decision |
|---|---|
| [0001](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0001-embedded-server-on-a-dedicated-game-thread.md) | Boot a real `ServerMain` in-process on a dedicated game thread |
| [0002](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0002-one-live-host-per-process.md) | One live host per process, a static registry keyed by scenario class |
| [0003](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0003-engine-compatibility-by-shape-probing.md) | Engine-version compatibility by shape probing in one shim |
| [0004](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0004-bridge-rendezvous-through-appdomain-slots.md) | Bridge rendezvous through AppDomain data slots |
| [0005](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0005-pure-decision-core-thin-io-shell.md) | Pure decision core with a thin IO shell |
| [0006](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0006-outcome-objects-on-expected-degrade-paths.md) | Outcome objects, not exceptions, on expected degrade paths |
| [0007](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0007-cli-carries-no-harness-copy.md) | The CLI carries no harness copy (under review) |

## Further reading

The full decisions table, error handling model, and out-of-scope list live in
`docs/specs/2026-07-02-atlas-design.md` in the repository. The empirical groundwork
(bootstrap gotchas, determinism evidence, prior art) lives in `docs/feasibility-spike.md`.

The vocabulary this page uses, with the synonyms it deliberately avoids, is on the
[[Glossary]] page.

Two mechanisms that hang off the layers above are documented on their own pages: the
`EngineCompat` shim and the engine-assembly auto-staging preflight, which are what let one
build boot against several game versions ([[Compatibility]]), and the test player's
observation capture, which drains the packets the server sent that player out of its dummy
connection instead of rendering them ([[Client-Side Testing]]).
