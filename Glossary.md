# Glossary

One name per concept, so the wiki, the code comments and the console output all say the same
thing. Where a plausible synonym exists and is deliberately not used, it is listed under
"not". Every term resolves to a type, a member or a section of another page.

## Host lifecycle

| Term | Means | Not |
|---|---|---|
| **engine** | Vintage Story itself: `ServerMain`, its threads, its statics, its ModLoader. | Never the Atlas layer that boots it. |
| **host** | The Atlas object that owns one embedded server and its game thread: `ServerHost`. Also "the host layer" for `Atlas/Internal` as a whole, when the layer rather than one instance is meant. | "the engine", "the harness core" |
| **class host** | The host a given scenario class currently owns. `HostRegistry` grants exactly one at a time and records the owner. | "the class fixture". Atlas uses no xUnit class fixture anywhere. |
| **superseded host** | A host that a later `ServerHost` boot displaced: its tick feed was severed by the boot's rendezvous reset, so every tick wait on it hangs. `ServerHost.IsSuperseded`. See [[Architecture]]. | "stale host", "orphaned host" |
| **dead class** | A scenario class whose host crashed, whose scenario was abandoned after a watchdog timeout, or, since 0.16.1, whose first boot failed. `HostRegistry.MarkDead` and `MarkBootFailed` record it by type; later scenarios of the class fail fast. The standard sentence is "marks the class host dead". | "poisoned class", "failed fixture" |
| **boot** | Starting one embedded server: preflight, staging, `PreLaunch()`, `Launch()`, then the first pump passes. `ServerHost.StartAsync`. | "startup", "spin-up" |
| **game thread** | The one thread per host that calls `Launch()` and then every `Process()`. Vintage Story requires this; see [[Architecture]]. | "the main thread", "the server thread" |
| **pump** | The loop on the game thread that alternates `Process()` with draining the scheduler queue. | "the run loop" |
| **pass** | One iteration of the pump. | "cycle", "frame" |
| **tick** | One fire of the engine's server tick event, as observed by the bridge's tick listener. `World.Ticks(n)` counts these. The full contract is in [[Writing Scenarios]]. | "frame". Not a fixed simulation step: the engine has none. |
| **entity-simulation tick** | The engine's own entity-simulation counter, sampled once per pass. `IWorldSession.EntitySimulationTicks`, `EntitySimulationTickCounter`. Distinct from a tick. | "sim tick" in prose |
| **scheduler** | The `SynchronizationContext` installed on the game thread that scenario continuations return to: `GameThreadScheduler`. | "the dispatcher", "the queue" |
| **bridge** | `AtlasBridge`, the server-side `ModSystem` that captures `ICoreServerAPI` and feeds ticks back out. | "the shim". That is `EngineCompat`. |
| **world** | The game world a host booted: its blocks, entities, savegame data and calendar. | "the map", "the save" (a save is a file) |
| **world session** | The scenario-facing surface over that world: `IWorldSession`, the `World` property on `AtlasScenarioBase`. | "the world API" |

## Isolation and snapshots

| Term | Means | Not |
|---|---|---|
| **isolation mode** | What a scenario asked for in the clean-world slot before its body runs: shared world, `FreshWorld`, `RollbackWorld` or `RestartWorld`. The enum is `WorldIsolation`. | "isolation level" |
| **recycle** | Disposing the class host and booting a replacement with a new world and a new scratch path. What `FreshWorld` costs. `HostRegistry.RecycleAsync`. | "reboot" unqualified: it does not say whether the world carries over. |
| **restart** | Shutting the class host down gracefully so its world persists, then booting a replacement against that persisted save. What `RestartWorld` costs. `HostRegistry.RestartAsync`. | "reboot" unqualified, for the same reason. |
| **snapshot** | The captured world state a rollback restores to: `WorldSnapshot`, captured lazily at a class's first rollback request. | "checkpoint", "backup" |
| **rollback** | Restoring the class world to its snapshot in place, without a boot. What `RollbackWorld` costs. See [[Writing Scenarios]] for what it does and does not restore. | "reset", "revert" |
| **degrade** | A rollback that could not be trusted and fell back to a full recycle, with a structured reason: `RollbackDegradeReason`, worded once in `RollbackDegrade.Describe`. Reported in the scenario's own test output, and fatal only under `StrictIsolation`. | "rollback failure": the scenario still runs against a clean world. |
| **harvest** | Shutting a host down gracefully and taking the world save it persisted. `atlas fixture` does it through `HostRegistry.ShutDownAndHarvestSavePathAsync`; `RestartAsync` does the same thing inline, disposing the host and reading the save out of its scratch path. | "export", "dump" |
| **isolation summary** | The per-class line printed at a host hand-off, totalling that class's captures, rollbacks, degrades, recycles and restarts. `IsolationTally`, `IsolationSummarySink`. | "the isolation report" |

## Staging and scratch

| Term | Means | Not |
|---|---|---|
| **install** | The Vintage Story install directory `VINTAGE_STORY` points at: the one holding `VintagestoryLib.dll` next to `VintagestoryAPI.dll`. `VsInstall.Locate` checks for `VintagestoryLib.dll`. | "the game folder", "the binaries folder" |
| **scratch directory** | The per-host temp directory under the system temp path: `<temp>/atlas/<guid>`. It holds the staged mods, the world save and the logs, and it is swept when the host is released if the class is green, kept when it is red. `ScratchRetention`, `ServerHost.DataPath`. | "the temp dir", "the workspace" |
| **data path** | The engine's `--dataPath` for that host. It is the scratch directory, not a folder inside it, so "the scratch data path" names the same place. `Saves/`, `ModConfig/`, `TestMods/`, `BridgeMod/` and `server-main.log` all live under it. | two separate directories. There is one. |
| **mod staging** | Copying the mod(s) under test, plus `AtlasBridge.dll` into its own folder, into the scratch directory before boot. `ModStager`. See [[Mod Staging]]. | bare "staging", which is ambiguous. |
| **engine-assembly staging** | The preflight that brings a consumer's `VintagestoryAPI.dll` and `Newtonsoft.Json.dll` onto the install's bytes so one build can run against several game versions. `EngineStager`. See [[Compatibility]]. | bare "staging", for the same reason. |
| **seeding** | Copying declared data files, and optionally a prebuilt world save, into the data path before boot. `DataSeeder`, `[AtlasDataFiles]`. | "fixture loading" |
| **fixture** | A prebuilt input, and only that: a world save at `[AtlasWorld(SaveFile = ...)]`, or a data-file tree. | An Atlas host, an xUnit class fixture, or a scenario's setup. |
| **builder scenario** | The ordinary `[AtlasScenario]` whose job is to build a world for `atlas fixture --scenario` to harvest. See [[CLI]]. | "fixture scenario" |

## Players and observations

| Term | Means | Not |
|---|---|---|
| **test player** | A headless player joined over an in-memory dummy socket pair, world-present and interactable: `ITestPlayer`, `IWorldSession.JoinPlayer`. | "fake player", "bot", "client" |
| **join** | Bringing a test player into the world, through to `EnumClientState.Playing`. `JoinPlayer`. | "spawn", which is what an entity does. |
| **connected** | Whether the server still has that player registered: `ITestPlayer.IsConnected`, false once the server dropped the player. It reports the settled truth, so wait for it with `Until` rather than asserting right after a kick. | "alive", "online" |
| **client observations** | The subset of what the server sent that player (highlights, particles, mod-channel packets, chat lines, entity arrivals and departures, player data, player-group listings), taken out of its dummy connection on every pass instead of being rendered: `IClientObservations`, `ITestPlayer.Client`. See [[Client-Side Testing]]. | "client state", "the client" |

## Command line

| Term | Means | Not |
|---|---|---|
| **worker** | One `atlas run --worker` subprocess running one scenario class and reporting as JSONL on stdout. | "child", "agent" |
| **orchestrator** | The `atlas run --parallel` process that spawns workers and aggregates their events: `ParallelRunner`. | "the coordinator", "the master" |
| **worker protocol** | The versioned JSONL event stream between the two, `v: 1`, additive only: `WorkerProtocol`, `WorkerEvent`. | "the IPC protocol" |
| **scenario filter** | The ordinal, case-insensitive display-name substring that selects scenarios: `--filter` on `run`, `--scenario` on `fixture`. Both are `ScenarioFilter`; `fixture` adds the rule that it must match exactly one. | Two different mechanisms. There is one. |

## Scenario and test

Not a rename, a rule about which word belongs where.

- **scenario** is Atlas's unit of work: an `[AtlasScenario]` method on a class deriving from
  `AtlasScenarioBase`, running on the game thread against a world. Use it in the wiki, in
  the public API docs, and in anything a user reads.
- **test** is xUnit's word, and Atlas keeps it at the xUnit boundary, where the types are
  xUnit's own: `AtlasTestCase`, `AtlasTestRunner`, `AtlasTestInvoker`, `testClass`, the TRX
  report, `dotnet test`. Renaming those would fight the framework.

So: a scenario class is also a test class, and both names are correct in their own layer.
Anywhere the layer is ambiguous, "scenario" wins.
