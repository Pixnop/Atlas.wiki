# Writing Scenarios

## Attribute reference

### `[assembly: AtlasMods(params string[] paths)]`

Assembly-level. Declares the mod(s) staged for every scenario class in the assembly. Paths
are resolved relative to the test assembly's own output directory, not the source tree.
Accepts a folder, a `.zip`, or a `.dll`, exactly what the game's own mod loader accepts. See
[[Mod Staging]] for the full resolution rules and the MSBuild `ProjectReference` sugar.

### `[assembly: CollectionBehavior(DisableTestParallelization = true)]`

Standard xUnit attribute, required in every Atlas test assembly. Atlas hosts at most one
live server per process; scenario classes must run sequentially. `HostRegistry` enforces
this at runtime rather than relying on it silently: requesting a second host concurrently
throws `AtlasSetupException`. See [[Troubleshooting]].

### `[AtlasWorld]` (class level)

Declares the world configuration a scenario class runs against. All properties are optional:

| Property | Default | Meaning |
|---|---|---|
| `Seed` | `424242` | World seed. Identical seeds produce identical worlds. |
| `WorldType` | `"superflat"` | Type of world to create. |
| `PlayStyle` | `"creativebuilding"` | Play style for the world. |
| `Mods` | `[]` | Extra mod paths for this class, appended after the assembly-level ones (the only ones staged when `ExcludeAssemblyMods` is true). |
| `SaveFile` | `null` | Path to a prebuilt world save (`.vcdbs`), absolute or relative to the test assembly's directory. When set, the class boots against a copy of that save instead of generating a world, and `Seed`/`WorldType`/`PlayStyle` are ignored. See World fixtures below. |
| `StrictBootDiagnostics` | `false` | Since 0.14.0. If true, the class fails to boot, naming every offending entry, when the engine logged a `Warning`-or-above diagnostic during boot. Since 0.16.1 a class whose first boot fails is not booted again: the first scenario sees the failure, the others fail at once with it. See [[Boot Diagnostics]]. |
| `ExcludeAssemblyMods` | `false` | Since 0.14.0. If true, the class boots without the assembly-wide mod set (`[assembly: AtlasMods]` and MSBuild `AtlasMod` references); only its own `Mods` are staged. See [[Boot Diagnostics]]. |

The defaults are deliberately fast and deterministic: superflat worldgen and a fixed seed
keep boot time low and results reproducible.

### `[AtlasDataFiles]` (assembly or class level, repeatable)

Declares files to seed into the embedded server's scratch data path **before it boots**, so
files a mod reads during startup, most commonly `api.LoadModConfig("….json")` from
`ModConfig/` in `StartServerSide`, are already in place. Without seeding, that one-shot
startup read returns `null` and the mod runs unconfigured for the whole scenario class.

Each source path (a file or a directory, resolved like mod paths: absolute or relative to
the test assembly's directory) is copied into the data path before `ServerMain` launches. A
directory's *contents* are copied, not the directory itself, into `TargetPath`; a file lands
inside `TargetPath` under its own name. Two equivalent styles:

```csharp
// Point a fixture folder at a specific data-path subfolder:
[AtlasDataFiles("fixtures/ModConfig", TargetPath = "ModConfig")]

// Or lay the fixture tree out like the data path itself and overlay it onto the root:
[AtlasDataFiles("fixtures/serverdata")]   // contains ModConfig/mymod.json, Macros/…, etc.
```

| Property | Default | Meaning |
|---|---|---|
| `SourcePaths` | (constructor) | One or more source files or directories to copy. |
| `TargetPath` | `""` | Directory under the data path to copy into, e.g. `"ModConfig"`. Empty targets the data path root. Must stay inside the data path: rooted paths and `..` segments that escape it fail the boot. |

Assembly-level attributes apply to every scenario class; class-level attributes are copied
after them, so on a file name collision the class-level seed wins. A missing source path (or
a `TargetPath` escaping the data path) fails the boot with `AtlasSetupException` naming the
offender. `samples/SampleConfigMod` plus `ConfigScenarios` in `samples/Sample.Scenarios`
demonstrate the end-to-end pattern.

#### Ports frozen in a data file

Files are copied as they are, so a mod whose config names a port has to have it frozen in the
fixture, and usually in a C# constant next to it. Keep that port **below 32768**, outside the
operating system's ephemeral range:

| OS | Default ephemeral range | How to read it |
|---|---|---|
| Linux | 32768 to 60999 | `cat /proc/sys/net/ipv4/ip_local_port_range` |
| Windows (Vista and later) | 49152 to 65535 | `netsh int ipv4 show dynamicport tcp` |

The test platform itself takes ephemeral ports on every run: `vstest.console` listens on one
for the whole run, the test host connects to it from another, and the closed socket lingers in
TIME_WAIT for about a minute. When one of them lands on the port your fixture froze, the mod
cannot bind, logs an error at boot, and every scenario of the class fails. It depends on the
run, so the suite goes red now and then without any change.

A fixed port also forbids two runs of the same suite on one loopback, two CI jobs on one
runner or a local run next to a watch loop: the second server cannot bind, and the failure is
not always clean. A suite that read a metrics endpoint on its mod's port reported its second
run reading the first run's server instead of failing. Run such a suite one at a time.

A placeholder in data files that Atlas would resolve to a free port per host, and expose to
the scenario, is not implemented. It is tracked in
[#186](https://github.com/Pixnop/Atlas/issues/186).

### `[AtlasScenario]` (method level)

Marks an `async Task` method as a scenario, discovered like `[Fact]` and run on the embedded
server's game thread.

| Property | Default | Meaning |
|---|---|---|
| `FreshWorld` | `false` | If true, the class host is recycled (server + world reboot) before this scenario runs, instead of reusing the world shared by the rest of the class. |
| `RollbackWorld` | `false` | If true, the class host's world is rolled back to its snapshot before this scenario runs: the same clean-world slot in the lifecycle as `FreshWorld`, but without rebooting the server, roughly 25x faster. See The isolation trilogy below for what a rollback does and does not restore. |
| `RestartWorld` | `false` | If true, the class host is shut down gracefully (the engine's shutdown persists the world save) and a replacement host boots against that save before this scenario runs: the same world on a genuinely restarted server, for scenarios asserting on what actually persists. See The isolation trilogy below. |
| `StrictIsolation` | `false` | Rollback only: a degraded rollback fails the scenario with `AtlasIsolationException` instead of silently falling back to a full host recycle. Setting it without `RollbackWorld` is a setup error (nothing else can degrade). |
| `TimeoutMs` | `60000` | Maximum wall-clock time, in milliseconds, the scenario may run before an off-thread watchdog fails it and marks the class host dead. A scenario that waits for long has to raise it: see Long scenarios under Time model. |

The three world flags (`FreshWorld`, `RollbackWorld`, `RestartWorld`) are mutually
exclusive: setting any two on the same scenario is a setup error, resolved before any boot.

`TimeoutMs` deliberately does not reuse xUnit's own `[Fact(Timeout = ...)]`: xUnit posts its
timeout continuation back through `SynchronizationContext.Current`, which for an Atlas
scenario is the game thread's own queue. If the game thread itself is the thing that is
stuck, that continuation never drains and the test hangs forever instead of failing. Atlas
enforces `TimeoutMs` from an independent watchdog thread instead.

### `[AtlasTheory]` (method level)

The theory-style counterpart to `[AtlasScenario]`, contributed by Seggr (Atlas's first
external contribution). Combine it with `[InlineData]`, `[MemberData]` or any other xUnit
`DataAttribute`, and each data row runs as its own scenario on the embedded server's game
thread, with the row's values in its display name and rows passing or failing
independently:

```csharp
[AtlasTheory]
[InlineData("game:chest-east")]
[InlineData("game:chest-west")]
public async Task Chest_is_placeable(string chestCode)
{
    BlockPos pos = World.Spawn.Offset(1, 1, 0);
    World.SetBlock(chestCode, pos);
    await World.Ticks(5);
    Assert.Equal(chestCode, World.BlockAt(pos).Code.ToString());
}
```

Behavior worth knowing:

- **Same settings as `[AtlasScenario]`, applied per row.** `FreshWorld`, `RollbackWorld`,
  `RestartWorld`, `StrictIsolation` and `TimeoutMs` mirror `[AtlasScenario]` exactly. Each
  data row is a full scenario of its own, so a world flag buys its isolation for every row,
  and the same mutual exclusions apply.
- **xUnit's own theory behavior is inherited, not reimplemented.** Serializable rows are
  pre-enumerated at discovery time into one test case each, so they appear individually in
  VS Test Explorer; non-serializable data falls back to xUnit's standard
  runtime-enumerating test case; a theory with no data fails with xUnit's own
  "No data found for ..." error.
- **Rows run sequentially**, like every other scenario of a class, and
  `atlas run --parallel` keeps a theory's rows together with their class's worker.

## IWorldSession surface

`AtlasScenarioBase.World` (an `IWorldSession`) is the entry point. Every member runs on the
game thread.

| Member | Kind | Notes |
|---|---|---|
| `Api` | Escape hatch | Raw `ICoreServerAPI`. See below. |
| `Spawn` | Query | Default spawn position, resolved to terrain height. |
| `Calendar` | Query | The world's game calendar. |
| `BlockAt(pos)` | Query | Block at a `BlockPos`. |
| `BlockEntityAt<T>(pos)` | Query | Block entity at a position, cast to `T`, or `null`. |
| `EntitiesIn(Cuboidi area)` | Query | Entities in an area, dimension 0 (kept for back-compat). |
| `EntitiesIn(WorldArea area)` | Query | Dimension-aware entity query. See Dimensions below. |
| `SetBlock(blockCode, pos)` | Action | Sets a block by asset location code. |
| `PlaceSchematic(path, origin)` | Action | Places a block schematic with its minimum X/Y/Z corner at `origin`; returns the placed block count. See Schematics below. |
| `PlaceSchematic(path, origin, mode)` | Action | Same, but placing with `mode` instead of the replace mode stored in the schematic. |
| `SpawnEntity(entityCode, pos)` | Action | Spawns an entity by asset location code, in `pos`'s dimension. |
| `PositionOf(entity)` | Query | Since 0.16.0. A copy of the entity's server-side position, dimension included, read the same way on 1.21 and 1.22. See Test players below. |
| `WaitForPosition(entity, arrived, timeoutTicks = 600)` | Time | Since 0.16.0. `await`; polls `arrived` on the entity's position once per tick and returns the position that satisfied it, throws `ScenarioTimeoutException` on timeout. See Test players below. |
| `ExecuteCommand(command)` | Action | `await`; runs a server command as the console and returns a `CommandResult`. See Command results below. |
| `Ticks(count)` | Time | `await`; waits for `count` server ticks. |
| `Until(predicate, timeoutTicks = 600)` | Time | `await`; polls `predicate` once per tick, throws `ScenarioTimeoutException` on timeout. |
| `CurrentTick` | Time | Since 0.16.0. The number of ticks counted on this world's host: the unit of `Ticks` and `Until`, and of the `Tick` on the entity, player-data and group records of `Client`. Restarts at 0 on a new host. See [[Client-Side Testing]]. |
| `EntitySimulationTicks` | Time | Monotonic count of the embedded server's real entity-simulation ticks. See The tick contract below. |
| `BootDiagnostics` | Query | Since 0.14.0. Every engine log entry at `Warning` level or above since the boot started. See [[Boot Diagnostics]]. |
| `MeasureTicks(count)` | Time | Since 0.14.0. `await`; runs `count` ticks while measuring game-thread busy time, wall time and allocations. See [[Measuring Server Cost]]. |
| `SaveNow()` | Action | Since 0.16.0. `await`; runs the engine's world save and completes once it is written out. See SaveNow below. |
| `JoinPlayer(name)` | Action | `await`; joins a headless test player. See Test players below. |
| `StatsOf(entity)` | Query | Read-only stats view over any entity. See Test players below. |

Helpers on `BlockPos` (via `BlockPosExtensions`): `Offset(dx, dy, dz)` and `Area(radius)` for
building positions and areas around a reference point. They live in the `Atlas.Api` namespace, so
a scenario file needs `using Atlas.Api;` (the engine's own `BlockPos.Offset` takes a
`BlockFacing`, and without the using the three-integer call does not compile).

## Boot diagnostics

Since 0.14.0, a scenario can assert that a mod booted clean instead of
relying on `server-main.log`:

```csharp
[AtlasScenario]
public Task Mod_Should_LoadWithNoErrors()
{
    Assert.DoesNotContain(World.BootDiagnostics, e => e.Level is EnumLogType.Error or EnumLogType.Fatal);
    return Task.CompletedTask;
}
```

`World.BootDiagnostics` keeps growing for as long as the class host is alive, scenario time
included, so it is not boot-only. `[AtlasWorld(StrictBootDiagnostics = true)]` (see the
attribute table above) fails the class's boot outright instead. Full reference, including
what each entry carries: [[Boot Diagnostics]].

## Time model

Scenario code advances the world explicitly; nothing ticks on a wall-clock timer behind your
back except the server itself.

- `await World.Ticks(count)`: waits for `count` server ticks to elapse.
- `await World.Until(predicate, timeoutTicks = 600)`: polls `predicate` once per tick until it
  returns true, or throws `ScenarioTimeoutException` (carrying the number of ticks waited)
  once `timeoutTicks` elapses.
- `World.CurrentTick` (since 0.16.0): the number of harness ticks counted so far on this world's
  host, the unit `Ticks` and `Until` count in and the `Tick` that observation records carry. It
  belongs to the host, so it restarts at 0 when a new host boots (`FreshWorld`, `RestartWorld`,
  or a rollback that had to recycle the host).
- `World.EntitySimulationTicks`: a monotonic counter of the embedded server's real
  entity-simulation ticks. Read it before and after a stretch of `Ticks(n)` and the delta is
  the exact number of entity-simulation ticks the server ran, so an entity-tick-frequency
  probe (a counting behavior on a spawned entity, say) can `Assert.Equal(counterDelta,
  probeTicks)` instead of settling for a ratio.
- `await World.MeasureTicks(count)` (since 0.14.0): runs `count` ticks like
  `Ticks(n)` while measuring the game thread's per-pass busy time, wall time and allocations,
  for profiling a code path or gating a CI performance baseline. See
  [[Measuring Server Cost]].

Both `Ticks` and `Until` are **tick-based**, not wall-clock: they only make progress while
the server is actually ticking. This is different from `TimeoutMs` on `[AtlasScenario]`, which
is a wall-clock watchdog running on an independent thread, specifically to catch the case
where ticking itself has stalled (host-dead semantics): once the watchdog fires, the scenario
fails with `ScenarioTimeoutException` and `HostRegistry` marks the class host dead, so every
later scenario in that class fails fast instead of trying to reuse a host whose game thread
may still be running the abandoned scenario.

### The tick contract

Vintage Story has **no fixed simulation step**. One Atlas tick is one fire of the engine's
1ms game-tick listener, at most one per `ServerMain.Process()` pass; at the engine's default
33.33ms pacing a pass, an Atlas tick and an entity-simulation tick (a separate 20ms-stride
server system) happen to line up 1:1, but that alignment is emergent from the default pacing,
not a promise the engine makes. So `await World.Ticks(n)` guarantees the server advanced `n`
game-tick fires and no more: it does NOT guarantee `n` entity-simulation ticks, `n` of any
other system's ticks, or any wall-clock duration. When you need the entity-simulation count
exactly, read `World.EntitySimulationTicks` rather than inferring it from `Ticks(n)`.
`Ticks(n)` semantics are deliberately unchanged; the counter is the addition.

`EntitySimulationTicks` reads the engine's own record of the entity-simulation system's last
tick, sampled once per pass, so it observes every fire exactly once and the counter delta is
exact for an unthrottled entity on every supported engine. One caveat when a server fork
throttles entity ticks by distance (the Stratum distance-band throttle is the field example):
**anchor an entity-timing probe to `player.Entity.Pos`, not world spawn.** The engine spawns
a new player at a randomized offset from world spawn (up to the play style's spawn radius, 50
blocks on the defaults), so a probe placed at world spawn lands a random distance from the
player and can straddle the fork's near/mid throttle band, counting full ticks on one run and
half on the next. Anchored to the player's own position the distance is fixed and the count is
stable (this was the long-standing "half the ticks on some runs" mystery: a throttle keyed on
the randomized spawn, never an Atlas artifact).

On an engine whose tick machinery has drifted from the measured layout, `EntitySimulationTicks`
degrades at boot behind a one-time warning and only reading the property throws (naming the
drifted symbols); the rest of the time model, `Ticks` and `Until` included, is unaffected. The
full measured contract (decompiles across 1.20.12, 1.21.7 and 1.22.3 plus the Stratum fork, and
instrumented live runs) is written up in
[docs/specs/2026-07-14-tick-contract.md](https://github.com/Pixnop/Atlas/blob/main/docs/specs/2026-07-14-tick-contract.md).

### Counting

**Count the work, do not only check that nothing failed.** A server that dropped work quietly
still answers commands and keeps ticking, so "no exception, server still up" passes on it. A
count does not.

For entity ticking the engine gives you the number to compare with. `World.EntitySimulationTicks`
counts the entity-simulation passes the server ran, and a behavior that counts its own
`OnGameTick` calls on an entity nothing throttles sees one per pass, so over a window the two
deltas are equal:

```csharp
internal sealed class TickCounter : EntityBehavior
{
    public int Ticks;

    public TickCounter(Entity entity) : base(entity) { }

    public override void OnGameTick(float deltaTime) => Ticks++;

    public override string PropertyName() => "mymod:tickcounter";
}

[AtlasScenario]
public async Task Entity_Should_TickOncePerSimulationTick_When_NothingThrottlesIt()
{
    ITestPlayer player = await World.JoinPlayer("Anchor");
    Entity dummy = World.SpawnEntity("game:strawdummy", player.Position.Offset(3, 1, 0));
    TickCounter counter = new(dummy);
    dummy.SidedProperties.Behaviors.Add(counter);
    await World.Ticks(60);                      // let it settle before the window opens

    int before = counter.Ticks;
    long simBefore = World.EntitySimulationTicks;
    await World.Ticks(150);

    long simDelta = World.EntitySimulationTicks - simBefore;
    long entityDelta = counter.Ticks - before;
    Assert.True(simDelta > 0, "no entity-simulation ticks elapsed");
    Assert.True(entityDelta == simDelta, $"{entityDelta} entity ticks vs {simDelta} sim ticks");
}
```

This ran as written on 1.21.7, 1.22.3 and 1.22.7, 150 against 150 each time. Its usings are
`Atlas.Api` (for `Offset`), `Vintagestory.API.Common` (`EntityBehavior`) and
`Vintagestory.API.Common.Entities` (`Entity`).

The assertion is an equality on purpose, because a looser bound passes on the failure it exists
to catch. In Stratum a race on a cached player list threw on the game thread and aborted one
whole entity-simulation pass: no entity ticked in it and no tick listener ran. The engine logged
the exception and carried on, so a check that the server was still up would have passed. The
probe read 149 entity ticks against 150 simulation ticks, and a bound of "at least 140 of the
150" would have let that through.

The equality needs an entity the engine ticks on every pass. A fork that throttles entity ticks
by distance breaks it for one far from every player, which is why the tick contract above says to
anchor such a probe to the player's own position. The same shape fits any other count with an
exact expected value, such as the messages a mod sent on its channel against the sends it made.

**When the right count depends on timing, wait for it against a wide bound and do not pin a
rate.** A floor like "at least 20 events in 300 ticks" holds on the machine it was tuned on and
fails on a slower CI runner. A tick is one server pass, and what the server does in a pass is not
fixed: a listener on a millisecond interval fires by the wall clock, at most once per pass (the
engine compares the elapsed milliseconds with the interval), work handed to a background thread
lands whenever that thread gets the CPU, and random-tick sampling stacks several rate factors
of its own. Stratum's random tick scenarios first asserted a conversion rate and found it flaky on
slow CI runners, where those stacked factors can slow the sampling several-fold. They now wait
for one conversion inside a long bound:

```csharp
// CountConverted: a helper of your own that counts the blocks the mod has changed.
await World.Until(() => CountConverted(platform) > 0, timeoutTicks: 2400);
```

The negative case gets an exact zero after a fixed window, next to a positive control that shows
the machinery was running (the same shape as the absence recipe in [[Client-Side Testing]]). The
wide bound costs nothing on a fast machine, since `Until` returns on the tick the count is
reached, and only a failing scenario pays for all of it. Raise `TimeoutMs` with it: 2,400 ticks
is about 80 seconds at the default pacing, and the watchdog defaults to 60 seconds (see Long
scenarios below).

### Long scenarios

A scenario that waits for in-game minutes (a cooldown, a decay cycle, a soak) has to deal with
a timeout and with a silent terminal.

**Raise the timeout.** `TimeoutMs` defaults to `60000` on both `[AtlasScenario]` and
`[AtlasTheory]` (per row). There is no assembly-wide setting and no environment variable, so
each long scenario sets its own:

```csharp
[AtlasScenario(TimeoutMs = 300_000)]
public async Task Crop_ripens_over_a_season() { /* ... */ }
```

The watchdog times the scenario body only: the class's boot, and the recycle, rollback or
restart that `FreshWorld`, `RollbackWorld` or `RestartWorld` asks for, run before it starts.
A tick takes about 33 ms at the engine's default pacing (150 ticks took 5.0 seconds on
1.22.3), so 60 seconds is roughly 1,800 ticks: `await World.Ticks(2400)` alone outlasts the
default. When the watchdog fires, the scenario fails with `ScenarioTimeoutException: Scenario
exceeded its 60000 ms watchdog.` followed by the sentence that names the limit (the `TimeoutMs`
of its `[AtlasScenario]` or `[AtlasTheory]`, the value in force being the number in the first
sentence) and the class host is marked dead (see Time model above). The failure is reported
with the time the scenario ran, about `TimeoutMs`: since 0.16.0 the console and the TRX show
60 s, where earlier builds, the 0.16.0 pre-releases included, showed 1 ms (xUnit records 0 for a
run that threw, and the VSTest adapter turns 0 into 1 ms). The next scenario of the class fails
at once through the abandoned host, which really takes no time, and reads 1 ms.
`World.Until` has its own bound in ticks, 600 by default (about 20 seconds, a
`ScenarioTimeoutException: Until predicate still false after 600 ticks (timeoutTicks is 600; pass a larger value to wait longer)`),
which `TimeoutMs` does not change whatever it says: pass a larger `timeoutTicks` too. The part
in parentheses is new in 0.16.1, and `World.WaitForPosition` gives the same message; the start of
it, which an assertion can match, has not changed.

**Expect silence.** At the default verbosity `dotnet test` prints nothing while a scenario
runs, and nothing at all for a passing one until the summary at the end of the run. The
server's own log goes to its log file, not to the terminal. A ten-minute scenario looks like a
hang.

**Follow progress.** Three things work, in order of reliability:

- Append to a file from the scenario and `tail -f` it. It does not depend on the runner or on
  the logger, and it survives a test host that gets killed:

  ```csharp
  File.AppendAllText(progressPath, $"{DateTime.Now:HH:mm:ss} step {i}, tick {World.CurrentTick}\n");
  ```

- Write to `Console.Error` (or `Console.Out`) and run with `--logger "console;verbosity=normal"`
  (or `detailed`). The test host's console output then streams as it happens, together with the
  engine's own log, a couple of hundred lines per class boot. The summary line changes shape
  at those verbosities: there is no `Passed!` line, so a script that greps for it needs
  another way to read the result (the TRX, or the exit code).
- Run the scenario with `atlas run` (see [[CLI]]). It prints a `PASS` or `FAIL` line as each
  scenario ends, and what the scenario writes to the console streams live. It is no more live
  than that inside one scenario.

`ITestOutputHelper` is no help for this: xUnit hands what a test wrote to the runner when
the test ends, so it shows up after the scenario, under the test's result at `detailed`
verbosity, or after the `PASS` line of `atlas run`. Break a long wait into several
`Ticks(n)` calls with a progress line between them, since nothing can print from inside one
`Ticks(2400)`.

## World lifecycle and isolation

- One scenario class equals one server, one fresh world, one scratch data path, shared by
  every scenario in that class. Not an xUnit class fixture: Atlas uses none, and
  `HostRegistry` owns the lifetime (see [[Architecture]]). **World state persists between
  scenarios of the same class** unless you opt out.
- Three per-scenario opt-outs cover the three things "a clean run" can mean:
  `[AtlasScenario(FreshWorld = true)]` (a brand-new world on a rebooted server),
  `[AtlasScenario(RollbackWorld = true)]` (the same world restored in place, no reboot) and
  `[AtlasScenario(RestartWorld = true)]` (the same world on a genuinely rebooted server).
  See The isolation trilogy below for how to choose.
- Cross-class isolation is total: every test class gets its own server, world, and scratch
  path.
- **Scenarios in a class run in no guaranteed order.** xUnit does not run test methods in
  source order, and runners differ: plain `dotnet test`, an IDE test explorer and `atlas run`
  can each pick a different one. Never write a scenario that depends on an earlier scenario of
  the same class having run, and read the ordering notes under `RollbackWorld` and
  `RestartWorld` below before mixing isolation modes in one class. Atlas ships no first-class
  scenario ordering ([#67](https://github.com/Pixnop/Atlas/issues/67),
  [ADR 0010](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0010-scenario-ordering.md)): a
  class that needs a strict sequence writes its own `ITestCaseOrderer`, the same way Atlas's
  own suites do internally.

### The isolation trilogy

| Mode | World | Server | Cost | Use when |
|---|---|---|---|---|
| `FreshWorld = true` | New | Rebooted | One full boot | The reset must also cover mod in-memory state that neither follows chunk/entity lifecycle events nor resyncs through the rollback hooks. |
| `RollbackWorld = true` | Same, restored to its snapshot | Kept running | Roughly 25x cheaper than a boot | The default fast reset: world state, joined players and mini-dimensions all return to the snapshot; the mod under test keeps its state in the world, follows lifecycle events, or resyncs through the rollback hooks. |
| `RestartWorld = true` | Same, carried across a real restart | Genuinely rebooted | One graceful shutdown plus one full boot | The scenario asserts on what actually survives a save/load round trip. |

The three modes are mutually exclusive: combining any two on the same scenario is a setup
error, resolved before any boot.

### FreshWorld: a new world on a new host

`FreshWorld = true` recycles the whole class host: the embedded server is disposed and a
new one boots into a new scratch data path. Fresh everything, at the cost of a full boot
(asset loading, mod loading, savegame open, spawn-chunk generation). It is the correctness
baseline the other two modes are measured against, and the fallback when they do not apply.

### RollbackWorld: restore the same world in place

`RollbackWorld = true` restores the class host's world to its snapshot without rebooting
the server, measured at roughly 25x faster than a recycle on the baseline superflat world.
Since 0.8.0 the rollback is universal: it covers joined test players and every
mini-dimension, so the earlier guards are gone and player-hosting or
mini-dimension-hosting classes roll back like any other.

Prefer `RollbackWorld` whenever a snapshot restore is a sufficient reset; that is now the
common case. Prefer `FreshWorld` when the reset must also cover one of the honest
boundaries below, chiefly mod in-memory state the mod does not resync through the rollback
hooks.

**What a rollback restores.**

- World state: blocks, block entities, chunk-stored entities, chunk moddata, savegame data
  (`SaveGame.ModData`, spawn, entity id counters) and the calendar.
- Every dimension: mini-dimension chunk columns round-trip through the snapshot,
  boot-time pregenerated ones included.
- Joined test players: position, watched attributes (health, saturation, custom mod trees,
  merged key-by-key so behaviors that cached sub-tree references keep working),
  inventories, world player data (game mode, move speed, picking range, spawn, hotbar
  slot, deaths) and per-player moddata. Players that joined AFTER the snapshot was
  captured are removed by the rollback, so the world returns exactly to its captured
  population; their names are freed, so a later scenario can rejoin them as brand-new
  players.
- Cooperating mods: a mod whose in-memory state is keyed to SaveGame data resyncs it
  through the `atlas:rollback:restored` hook. See Cooperating with rollback (mods) below.

**The honest boundaries.** What a rollback does NOT restore:

- Mod in-memory state, unless the mod resyncs it through the rollback hook: ModSystem
  fields, statics and caches that ignore chunk/entity lifecycle events keep their
  pre-rollback content. A mod with such state and no hook needs `FreshWorld`; Atlas
  deliberately ships no detection heuristics for this case.
- In-memory map chunk state (height maps, map moddata), which the engine keeps preferring
  over the restored blobs.
- For players: animation/interaction state (test players are headless) and
  privileges/roles, which are host-scoped, not world state.

**Lazy capture, and why ordering matters.** The snapshot is captured once per host, at the
class's first rollback-enabled scenario: that scenario runs against the world exactly as
captured, and later rollback-enabled scenarios in the class are rolled back to that same
snapshot. Classes that never set `RollbackWorld` pay nothing. The callout: anything a
NON-rollback scenario mutates before the first rollback-enabled one runs becomes part of
the snapshot, and every later rollback restores that polluted baseline, not the freshly
booted world. Source order does not fix this, because scenario order within a class is not
yours to pick (see World lifecycle and isolation above). Two things do: mark every mutating
scenario of the class `RollbackWorld = true`, so whichever one runs first captures the
freshly booted world and the others are restored to it, or split the shared-world scenarios
into their own class. Imposing an order with xUnit's own `[TestCaseOrderer]` also works, at
the author's risk: it makes the baseline depend on an order Atlas neither sets nor checks.
[ADR 0010](https://github.com/Pixnop/Atlas/blob/main/docs/adr/0010-scenario-ordering.md)
covers the tradeoff in full and closes it at this: no first-class ordering ships, since no
consumer has needed one.

**Fail closed, visibly.** If capture or restore fails for any reason (including engine
internals drifting in a future game version), Atlas falls back to the full host recycle:
the scenario still gets its clean world, just at `FreshWorld` cost instead of rollback
cost. A rollback failure can slow a run down, never corrupt it. Since 0.7.0 the degrade is
attached to the scenario's own test output, with the classified reason (a mod rollback
hook failure, engine internals drifted, or a generic capture/restore failure), the
one-line failure detail and the measured cost of the fallback recycle. That output travels
inside the test result, so it shows up in the IDE test explorer, in the TRX report's
per-test StdOut and under `atlas run`; the one-line stderr warning remains. Before 0.7.0
the stderr line was the only signal, invisible at normal `dotnet test` verbosity, so a
suite could silently pay full recycles everywhere while the author believed rollback was
active. The 0.7.0-era reasons `players joined` and `mini-dimension chunks loaded` are no
longer produced (both cases roll back now); already-recorded summaries and logs keep their
meaning.

**StrictIsolation: the speedup as a contract.** For suites that treat the rollback speedup
as a contract rather than an optimization, `[AtlasScenario(RollbackWorld = true,
StrictIsolation = true)]` makes a degraded rollback FAIL the scenario with an
`AtlasIsolationException` carrying the degrade reason, instead of silently recycling. The
host is still recycled before the failure surfaces, so later scenarios of the class keep
running on a clean world: strictness changes visibility, not safety. A genuine server
crash during the rollback attempt is never re-labelled and keeps surfacing as
`ServerCrashedException`. Setting `StrictIsolation` without `RollbackWorld` is a setup
error (only a rollback request can degrade, so there is nothing to be strict about).

**Per-class isolation summary, costs included.** When a scenario class hands its host off
(to the next class, a fixture harvest or process exit), Atlas prints one stderr line with
the class's isolation outcomes and their accumulated costs:

```
[Atlas] isolation summary for MyMod.Tests.MyScenarios: 1 capture (1.2 s), 3 rollback(s)
succeeded (0.4 s total), 1 degraded to a full host recycle (mod rollback hook failed x1;
7.2 s total), 0 FreshWorld recycle(s), 2 restart(s) (14.1 s total).
```

Since 0.9.0 the summary is emitted whenever the class ran ANY isolation mode; only classes
that never requested isolation stay silent. That closes two observability gaps:

- **FreshWorld-only classes are no longer silent.** They report their recycle count and
  measured cost, e.g. `2 FreshWorld recycle(s) (14.2 s total)`; the recycle is measured in
  the registry the same way restarts are.
- **The lazy first capture of a rollback class is its own line item** instead of being
  folded into the rollback count, so N rollback scenarios no longer read as N-1 restores:
  the summary starts with e.g. `1 capture (1.2 s), 3 rollback(s) succeeded (0.4 s total)`
  and the arithmetic is self-explanatory. Successful restores carry their measured total
  too. (Before 0.9.0 the same class summarized as `3 rollback(s) succeeded, ...` with the
  capture invisible inside the count.)

This is the honest place to see the isolation cost, which per-test durations hide: the
restore, recycle or restart happens outside the timed test body. Since 0.8.0 the costs are
explicit: the degrade breakdown carries the total cost of the fallback recycles, and the
restart count carries the total cost (shutdown + harvest + boot) of the class's restarts.
Each completed restart also reports its measured cost in the requesting scenario's own test
output, the same channel degrade reports use, so it lands in the IDE test explorer, the TRX
per-test output and `atlas run`, not only at end of class. Under `atlas run --parallel` the
summaries travel beyond stderr too: each worker emits them as `class-summary` protocol
events, the orchestrator prints each one live, repeats them under an "Isolation
summaries:" section in its final summary, and stores them as the aggregated TRX's
run-level output. The `class-summary` event follows the widened emission rule (it fires for
FreshWorld-only classes as well) and its `summary` string uses the new wording, but the
event's fields and `v` (still 1) are unchanged, per the protocol's additive rules.

**Boot-time mini-dimension pregeneration no longer disqualifies rollback.** In 0.7.0, a
fixture mod that pregenerated a mini-dimension at server boot silently degraded every
rollback of every class staging it, the classic dogfooding trap. Since 0.8.0 those chunk
columns are part of the snapshot, so pregenerating at boot is fine; creating
mini-dimensions on demand remains a snapshot-size optimization, not a requirement.

### Cooperating with rollback (mods)

A rollback restores the database and the live SaveGame, but it cannot know what a mod
derived from them into memory. A mod whose in-memory state is keyed to SaveGame data
desyncs on rollback unless it participates: the SaveGame snaps back to the captured
baseline while the mod's memory still describes the post-capture world (a registration
the restored world forgot, an id the restored allocator never handed out).

**When a mod needs the hook, and when it does not.**

- Needs it: registry-style in-memory state keyed on SaveGame data. A registry seeded from
  a persisted manifest, an id allocator, a generated-markers store: anything a mod rebuilds
  from `SaveGame.ModData` at boot.
- Does not need it: state that follows chunk/entity lifecycle events (block entity state,
  chunk moddata handlers, entity behaviors). The rollback drives unload and reload through
  the engine's own paths, so the mod sees the same events as a normal save/load.
- Neither lifecycle events nor a hook: that mod's in-memory state cannot be rolled back,
  and Atlas deliberately ships no detection heuristics. Scenarios over such a mod use
  `FreshWorld`.

**The contract.** Atlas pushes two engine event-bus events, synchronously on the game
thread. The event name plus the payload shape is the whole contract: a cooperating mod
references only VintagestoryAPI (never an Atlas assembly), and the listener is inert
outside Atlas runs, because the events never fire in production.

| Event | When | Payload (`TreeAttribute`) |
|---|---|---|
| `atlas:rollback:captured` | Once per capture, right after the snapshot is in memory | `version` (int, 1), `generation` (int, increments per capture) |
| `atlas:rollback:restored` | Every restore, AFTER the database and SaveGame globals (moddata included) are restored, and BEFORE any chunk column reloads | `version` (int, 1), `generation` (int, matching the capture), `restoreCount` (int, per generation, starting at 1) |

The `restored` timing is the load-bearing promise: when the handler runs,
`api.WorldManager.SaveGame` is already the restored object (the restore mutates the live
instance in place) and no chunk-loaded handler or tick has observed the world yet, so the
mod can resync before anything reads desynced state. The `captured` event is for the rarer
mod whose state is NOT derivable from SaveGame data and that wants to pair its own cheap
in-memory snapshot with Atlas's; most mods ignore it.

Subscribing is one line in `StartServerSide`:

```csharp
api.Event.RegisterEventBusListener(OnRollbackRestored, 0.6, "atlas:rollback:restored");
```

Library mods that other mods build on should subscribe above the 0.5 default (0.6 here),
mirroring `ExecuteOrder` at boot, so their state is coherent before their consumers'
handlers run.

**Write the handler as a reconciliation, not a boot re-hydrate.** The tempting shortcut,
re-running the boot seed loop as-is, is wrong in both desync directions: it re-seeds (or
refuses as duplicates) entries that are still live in memory, and it leaves post-capture
registrations alive without releasing their ids or running their teardown. Model the
handler on Manifold's real one, the first shipped consumer: refactor the boot hydrate into
a re-runnable reconciliation with three passes (at boot the drop pass is a no-op, so it
reduces to the original seed loop).

```csharp
private void OnRollbackRestored(string name, ref EnumHandling handling, IAttribute data)
{
    // The SaveGame is already the restored one; reconcile memory against it.
    var manifest = LoadManifestFromSaveGame(); // the same read the boot seed uses

    // 1. Drop: purge every registration the restored manifest does not describe,
    //    through the mod's OWN teardown path, so ids are released, Destroyed fires
    //    and per-record cleanup runs. This forgets everything created after the
    //    capture, id reservations included.
    foreach (var record in registry.All.Where(r => !manifest.Describes(r)))
        registry.Purge(record.Code);

    // 2. Keep: records matching the restored manifest stay untouched. They carry
    //    in-memory configuration the manifest does not persist, and their state is
    //    coherent with the restored world.

    // 3. Re-seed: manifest entries memory lacks (a removal the rollback undid),
    //    exactly as at boot; then reload dependent stores from the restored moddata.
    foreach (var entry in manifest.Entries.Where(e => registry.Get(e.Code) is null))
        registry.SeedFromManifest(entry);

    generatedColumns.LoadFromBytes(sapi.WorldManager.SaveGame.GetData("mymod:genchunks"));
}
```

**Failure semantics.** The engine's event bus has no per-listener try/catch, so a handler
exception propagates into Atlas's push: the rollback degrades fail-closed to a full host
recycle under the `mod rollback hook failed` reason (the mod's exception type and message
embedded in the report), and fails the scenario under `StrictIsolation`. Do not swallow
exceptions to keep the rollback alive: a half-resynced mod is exactly the state rollback
exists to prevent, and the full recycle rebuilds the mod from scratch anyway.

**Validated on a real consumer.** The contract shipped against Manifold's real dimension
registry (a registry plus id allocator seeded from a SaveGame manifest, mini-dimensions
pregenerated at boot). With the reconciliation handler in place, the historical desync is
provably gone: a dimension whose first incarnation only a rollback removed can be
re-created under the same code, where it was historically refused as a duplicate. The
flipped suite ran 13 rollbacks with zero degrades under `StrictIsolation`, with restores
measured around 0.15 s.

### RestartWorld: the persistence round trip

`RestartWorld = true` restarts the server for real and carries the world over. Before the
scenario runs, the class host is shut down gracefully (the engine's shutdown persists the
world save), the save is harvested, and a replacement host boots against it in a fresh
scratch directory (the harvested file is deleted once the replacement is up). The scenario
then runs on a genuinely restarted server whose world survived a real save/load round
trip, so persistence scenarios (SaveGame moddata, manifests, whatever a mod writes for
reload) are finally writable. Neither of the other modes exercises this path: `FreshWorld`
throws the world away, and `RollbackWorld` restores state without restarting the server.

```csharp
// Seed the state at class-host boot (from your test fixture mod, or an
// [AtlasDataFiles]-seeded config the mod reads in StartServerSide), NOT from
// an earlier scenario in the same class: xUnit gives no execution-order
// guarantee within a class, so a seed-then-restart scenario pair can run in
// either order and fail intermittently.

[AtlasScenario(RestartWorld = true)]
public async Task Seeded_state_survives_a_server_restart()
{
    // Runs on a genuinely rebooted server; everything the fixture wrote at
    // boot (plus anything persisted since) went through a real save/load
    // round trip.
}
```

Semantics worth knowing:

- **No intra-class ordering**: scenarios in a class run in no guaranteed order (see World
  lifecycle and isolation above), so never depend on an earlier scenario having seeded state
  for a restart scenario; seed at class-host boot instead.
- **Cost: one graceful shutdown plus one full boot**, the same order of magnitude as
  `FreshWorld`. That is the point, not a defect: the boot IS the round trip under test. If
  the restart scenario is the first of its class (or the class does not own the live host
  yet), the class host is booted first and then restarted, so even a first scenario gets a
  genuine round trip; that case costs two boots.
- **Composition with `[AtlasWorld(SaveFile = ...)]`**: the restart carries forward the
  CURRENT world state, mutations made by earlier scenarios included, not the original
  fixture. A scenario that needs the pristine fixture back should use `FreshWorld`
  instead.
- **Fail hard, never fall back**: a failed harvest (no persisted save after the graceful
  shutdown) fails the scenario with an `AtlasSetupException`, and a crash while booting
  the replacement surfaces as-is. There is no silent degrade, which is also why combining
  `RestartWorld` with `StrictIsolation` is a setup error: a restart either works or fails
  the scenario hard, so there is nothing to be strict about.
- **Joined test players do NOT survive a restart**: their connections die with the host.
  Requesting a restart on a class that has joined test players fails the scenario with an
  `AtlasSetupException` rather than silently dropping them. Re-join players after the
  restart, use `RollbackWorld` (player-aware since 0.8.0) when a restored world is enough,
  or use `FreshWorld` when the carried-over world is not actually needed.
- **The restart's cost is visible**: each completed restart is reported in the requesting
  scenario's own test output with its measured cost (shutdown + harvest + boot), paid
  outside the scenario's reported duration, and counted with a running cost total in the
  per-class isolation summary (`2 restart(s) (14.1 s total)`).

### SaveNow: the save path without a restart

Since 0.16.0, `await World.SaveNow()` makes the engine save the world the way its autosave does
and completes once the save is written out. It reaches a mod's `GameWorldSave` handler (what it
stores in the SaveGame, what it writes next to it) and the savegame itself without paying for a
`RestartWorld`: assert on the result in place, and keep the restart scenario for the load half of
the round trip.

```csharp
[AtlasScenario]
public async Task Mod_stores_its_state_when_the_world_saves()
{
    await World.SaveNow();

    Assert.NotNull(World.Api.WorldManager.SaveGame.GetData("mymod:state"));
}
```

What the call does, in order: it waits until the engine is ready to autosave (no save in
flight, which covers the engine's own timed autosave and the background half of an earlier
save), runs `/autosavenow` and requires its completion message, then waits again for the
background half to finish. When the task completes, every `GameWorldSave` handler has run and the
savegame blob, the dirty chunks and the map chunks are in the database.

- **Handlers run once, on the game thread, with no tick in between.** The engine runs them
  inline while the server is suspended. Measured on 1.20.12, 1.21.7, 1.22.3 and 1.22.7: the
  pass blocks the game thread for 21 to 49 ms.
- **Nothing is changed around the save.** The timed autosave stays on, the background chunk
  unloader keeps running, and no chunk is marked for saving that a real autosave would not save.
  This is deliberately not the capture a `RollbackWorld` scenario performs, which turns both
  background writers off for the rest of the class and marks the mini-dimension chunks dirty:
  reusing that would hide the persistence bugs `SaveNow` exists to catch, such as a mod that
  relies on a chunk it never marked for saving.
- **It coexists with the isolation modes.** Inside a `RollbackWorld` scenario it saves the
  polluted world into the database, and the next restore puts the captured world back over it;
  before a `RestartWorld` scenario the restart's own save follows it.
- **It can fail.** An `AtlasSetupException` is thrown when the save machinery is still busy
  after 5000 ticks (about 165 seconds at the default pacing), before or after the save, or when
  the engine refuses the save: `/autosavenow` reports "not ready" and "backup in progress" as
  successes with other texts, and the exception quotes the one it got.
- **The engine announces the save in chat.** Every joined player receives the line "Saving game
  world....", so it shows in `Client.Chat()` and `Client.ChatLines()`. Call `Client.Clear()`
  before the save when the scenario then asserts on a player's chat, or the line is part of what
  it sees. See [[Client-Side Testing]].

## World fixtures (prebuilt saves)

A scenario class can boot against a prebuilt world instead of a generated one:

```csharp
[AtlasWorld(SaveFile = "fixtures/castle-world.vcdbs")]
public class SiegeScenarios : AtlasScenarioBase
{
    ...
}
```

The save is copied into the class's own scratch data path before the server boots, so:

- **The fixture is never written to.** Every test class runs against its own pristine copy;
  tests cannot corrupt the fixture or each other.
- **Any file name works.** The copy is renamed to the engine's pinned save name internally.
- **World generation settings are ignored.** `Seed`, `WorldType` and `PlayStyle` have no
  effect when a save is supplied: the savegame carries its own world configuration.
- **Version compatibility follows the engine's rules.** A save from an older game version is
  auto-upgraded on load, exactly as a dedicated server would.
- A missing fixture fails the boot fast with an `AtlasSetupException` naming the path.

To produce a fixture, either copy a save out of a normal game session, or build the world
with an ordinary builder scenario and let `atlas fixture` run it and harvest the save its
graceful teardown writes:

```sh
atlas fixture bin/Debug/net10.0/MyMod.Scenarios.dll \
      --scenario BuildsCastleWorld --out fixtures/castle.vcdbs
```

See the [[CLI]] page for the full `atlas fixture` reference and the builder-scenario
contract.

## Schematics (prebuilt structures)

For a single prebuilt *structure* rather than a whole world,
`IWorldSession.PlaceSchematic` is lighter than a world fixture: it loads a block schematic
(`.json`, e.g. a worldedit export) and places it with its minimum X/Y/Z corner at the
given position, returning the placed block count.

```csharp
[AtlasScenario]
public async Task Castle_gate_opens()
{
    BlockPos origin = World.Spawn.Offset(10, 0, 10);
    int placed = World.PlaceSchematic("fixtures/castle-gate.json", origin);
    Assert.True(placed > 0);
    ...
}
```

Behavior worth knowing:

- **Path resolution matches every other fixture path**: absolute, or relative to the test
  assembly's directory; the `.json` extension is optional.
- **Placement mirrors the engine's worldedit import**: blocks, decors, block entities
  (with their saved data) and any entities stored in the schematic; blocks extend toward
  positive X, Y and Z from the origin, in the origin's dimension.
- **Replace mode**: by default the schematic's own stored replace mode is used
  (`ReplaceAllNoAir` unless the exporting tool chose otherwise). The
  `PlaceSchematic(path, origin, mode)` overload overrides it, e.g.
  `EnumReplaceMode.ReplaceAll` stamps the schematic's full cuboid, clearing existing
  blocks where the schematic has air.
- A missing or malformed file fails with `AtlasSetupException` carrying the resolved path
  and the engine's error.

The division of labor: `[AtlasWorld(SaveFile = ...)]` loads a whole prebuilt world,
`PlaceSchematic` stamps a single prebuilt structure into the running one.

## The game-thread contract

Every member of `IWorldSession` runs on the game thread. The xUnit adapter posts your
scenario delegate onto a `SynchronizationContext` installed on that thread, and every `await`
continuation inside the scenario body returns to that same queue by default. This is what
makes direct, unsynchronized calls into the Vintage Story API safe from scenario code.

**Never call `ConfigureAwait(false)` inside a scenario body.** Doing so detaches the
continuation from the game thread's queue and hands it to the .NET thread pool instead, which
breaks the thread-pinning guarantee: subsequent game API calls in that scenario would run
off-thread, racing the server's own pump. This is a contract, not something Atlas detects or
enforces at runtime, so it is on you as the scenario author to avoid it.

## Dimensions

Vintage Story stores dimensions as stacked Y-offset slices of a single flat world: a
`BlockPos` carries a `dimension` field, and box queries against the engine are
dimension-correct as long as both corners of the box carry that same dimension.

- `WorldArea` is a `Cuboidi` paired with the dimension it lives in
  (`record struct WorldArea(Cuboidi Bounds, int Dimension)`), with an implicit conversion back
  to `Cuboidi` for call sites that only need the bounds.
- `EntitiesIn(WorldArea area)` is the dimension-aware query surface. `BlockPos.Area(radius)`
  returns a `WorldArea` that inherits the source position's dimension, so
  `World.EntitiesIn(pos.Area(5))` queries the same dimension `pos` is in.
- `EntitiesIn(Cuboidi area)` is kept for back-compat and is documented as dimension 0; it is
  implemented as `EntitiesIn(new WorldArea(area, dimension: 0))`.
- `SpawnEntity(entityCode, pos)` spawns the entity in `pos`'s dimension. This required an
  explicit fix: the underlying engine's `EntityPos.SetPos(BlockPos)` copies X/Y/Z only and
  does not read the source `BlockPos`'s dimension, so Atlas sets `entity.Pos.Dimension` from
  `pos.dimension` itself after `SetPos`.

Full custom-dimension end-to-end coverage (spawning a second dimension and asserting queries
stay isolated to it) is out of scope here: it requires a dimension-creating mod, and is
validated when a real consumer (Manifold) adopts this surface.

Two engine behaviors to know when a scenario puts a player in a custom dimension, both found by
Chart's probe while it tested 0.16.0 (the second also read in the engine):

- **The engine's ring follows the player's coordinates, not their dimension.** While a player
  stands in a custom dimension, the ring of chunk columns the engine requests and loads around
  them is made of overworld columns. A scenario that counts loaded columns, or the chunk
  packets a player was sent, sees the overworld ones too.
- **A forced send of a dimension's columns sends no map chunk.** `ForceSendChunkColumn(player,
  cx, cz, dimension)` only queues that column's chunks for the client; it never queues the
  column's map chunk, so the client gets chunk data without a map chunk it does not already
  hold.

## Command results

`ExecuteCommand` runs a server command as the console (admin role, every privilege) and returns
the command's outcome, so a scenario can assert directly on what a command did:

```csharp
CommandResult result = await World.ExecuteCommand("/time set day");
Assert.True(result.Ok, result.Message);
```

`CommandResult` carries:

| Member | Notes |
|---|---|
| `Ok` | Whether the command completed with `Success`. False for any other status, including a legacy command that ran (see below). |
| `Status` | Since 0.16.0. The engine's final `EnumCommandStatus` for the command, the same value as `Raw.Status`: `Success`, `Error` (the handler or a precondition such as a missing privilege refused it; `Raw.ErrorCode` says which), `NoSuchCommand` or `UnknownLegacy`. Never `Deferred`. |
| `Message` | The status message, already resolved through the game's localization: the engine's own text when it gave one, Atlas's sentence when a command that did not succeed gave none, and empty for a success with no message. See "Whose text `Message` holds" below. |
| `Raw` | The engine's raw `TextCommandResult`: `ErrorCode`, `Data`, the unresolved message (`StatusMessage`, null or empty when the engine gave none) and its parameters. |

Behavior worth knowing:

- The command text must include the leading slash; a slashless command throws
  `ArgumentException` (the engine's dispatch strips the first character unconditionally, so it
  would otherwise be silently misparsed).
- An **unknown command does not throw**: it completes with `Ok = false`,
  `Status == EnumCommandStatus.NoSuchCommand` and `Raw.ErrorCode == "nosuchcommand"`, so
  scenarios can assert on intentional failures, and tell a mistyped name from a command that ran
  and was refused (`Status == EnumCommandStatus.Error`).
- A command registered through the engine's **legacy `RegisterCommand` overloads** runs its
  handler and then reports `UnknownLegacy`, whatever the handler did. `Ok` is therefore false for
  it even though it ran; `Status` is how to tell that case apart from a refusal. `Ok` means
  `Status == Success` and nothing else.
- Commands whose argument parsing goes async (e.g. player lookups) complete on a later tick;
  the returned task follows them to their final result. The engine reports such a command as
  `Deferred` first and calls back again once the handler has run; only that final callback
  completes the task, so the result is never `Deferred` (a hand-built helper that returns on the
  first callback can stop at it).

**Whose text `Message` holds.** Look at `Raw.StatusMessage`. When it holds text, `Message` is that
text resolved, for a success and for a failure alike: a handler's own message, or one the engine
wrote itself (the `RequiresPlayer` precondition refuses a console caller with `Caller must be
player`). When it holds none, `Message` is empty for a success, and for every other status Atlas
writes a sentence of its own so that `Assert.True(result.Ok, result.Message)` still names the
failure:

```
Command '/lobby' failed with status 'NoSuchCommand' and error code 'nosuchcommand'.
```

The clause about the error code is left out when the result has none. Atlas writes that sentence
for a command nothing is registered under, for a legacy command (status `UnknownLegacy`, said to
have failed although its handler ran), and for an `Error` the handler returned with no message.
The sentence repeats the command line you passed, so an `Assert.Contains(...)` on `Message` can
match it by accident; assert on `Status` and `ErrorCode` to tell a refusal from a failure, and on
`Raw.StatusMessage` for the engine's own text. The 0.16.0 docs said `Message` is empty when the
command produced no message, which was true only of a success; the value has not changed.

This replaces the SaveGame side channel earlier versions needed for driving a fixture mod
through commands: register a command in the fixture mod, return a `TextCommandResult` from its
handler, and assert on it from the scenario.

A joined `ITestPlayer` has the same member, `ExecuteCommand(command)`, running the command with
that player as caller instead of the console. See `ITestPlayer` members below and
[[Client-Side Testing]] for how the two compare.

## Test players and entity stats

`IWorldSession.JoinPlayer(name)` joins a headless test player into the world: no rendering, no
real network. It works over the same in-memory dummy-network mechanism the game's own
singleplayer client uses to talk to its local server (a hand-wired dummy TCP/UDP socket pair,
carrying a single identification packet), which the server recognizes as a local connection and
admits without auth - exactly like real singleplayer. The result is a real, world-present
`EntityPlayer` with inventory, health, and every other behavior an ordinary connected player has.

Several players can be joined into the same world, one `JoinPlayer` call per distinct name; each
rides its own dummy socket on the embedded server, so joined players coexist and act
independently (own connection, own inventory, own entity) - enough for player-to-player
interaction scenarios.

**Joined players reach the Playing client state.** Since 0.9.0, `JoinPlayer` completes the
engine's own join sequence (it sends the real `ClientLoaded`/`PlayerReady` packets after
the inventory wait, so the server runs its own transition), and a joined test player ends
up in `EnumClientState.Playing` instead of sitting one state short of visible. Joined
players are therefore seen by everything that filters on `ConnectedClient.IsPlayingClient`
or counts Playing players (distance-based throttling, `GetPlayersAround`/`NearestPlayer`,
playing-count broadcasts), and the engine's `PlayerNowPlaying` (and, on 1.22+,
`PlayerReady`) events fire exactly as for a real client. The higher fidelity has observable
side effects: the join is announced in chat, the server streams world updates to the
player's inert dummy buffers, natural entity spawning considers test players, and test
players become valid interaction targets. Playing is the default with no opt-out: the
packets were originally skipped as out of scope, not because of a technical constraint, and
the decompiled 1.20.12/1.21.7/1.22.3 handlers confirmed every post-transition engine path
is safe for the dummy socket. A player kicked by a mod DURING the join keeps the earlier
behavior: `JoinPlayer` returns, the player never reaches `Playing`, and the kick is
observed via `ITestPlayer.IsConnected` (see Kicks below). A joined player that stays
registered without reaching `Playing` fails fast with an actionable `AtlasSetupException`
(engine drift diagnosis).

```csharp
[AtlasScenario]
public async Task Player_can_receive_and_carry_an_item()
{
    ITestPlayer player = await World.JoinPlayer("Tester");

    await player.GiveItem("game:bread-spelt-perfect", 3);
    await player.TeleportTo(World.Spawn.Offset(10, 0, 10));

    Assert.True(player.Stats.Health > 0);
    Assert.Equal(3, player.Player.InventoryManager.ActiveHotbarSlot.Itemstack.StackSize);
}
```

A joined test player is on the highest-privilege role, and `JoinPlayer` takes no role: see
Roles at join in [[Client-Side Testing]] for why, and the `PlayerJoin` recipe that gives an
observer the lower role from the first packet that depends on it.

`ITestPlayer` members (all run on the game thread):

| Member | Kind | Notes |
|---|---|---|
| `Entity` | Escape hatch | The live `EntityPlayer`. |
| `Player` | Escape hatch | The live `IServerPlayer`. |
| `IsConnected` | Query | `false` once the server has dropped the player (kick, ban). See below. |
| `Position` | Query | Current position as a `BlockPos`. |
| `Stats` | Query | `IEntityStats` view (see below). |
| `GiveItem(itemOrBlockCode, quantity = 1)` | Action | Resolves an item or block code and places the stack directly into the active hotbar slot. |
| `TeleportTo(pos)` | Action | Dimension-aware: calls `EntityPlayer.ChangeDimension` first if `pos.dimension` differs from the player's current dimension, since the engine's own `TeleportTo`/`TeleportToDouble` never read a `BlockPos`'s dimension (the same gotcha `SpawnEntity` works around). Completes once the engine has the player in the target chunk too, since 0.16.0. See Teleporting and the chunk index below. |
| `Say(message)` | Action | `await`; sends a chat line the way a real client's chat box does, so a `/command` runs through the server's normal chat path with this player behind it and its reply lands in `Client.ChatLines()`. See [[Client-Side Testing]]. |
| `ExecuteCommand(command)` | Action | `await`; runs a server command with this player as caller (real role and privileges, position and entity, not the console) and returns a `CommandResult`, skipping the network round trip `Say` takes. See Command results above and [[Client-Side Testing]]. |
| `Client` | Query | `IClientObservations`: the subset of what the server sent this player that Atlas decodes (block highlights, particles, mod-channel packets, chat lines, and since 0.16 entity arrivals and departures, player data and player-group listings), with no client process; every other packet is dropped as it arrives, without being decoded. See [[Client-Side Testing]]. |

`IWorldSession.StatsOf(entity)` returns the same `IEntityStats` view for **any** entity, not just
players - e.g. a creature spawned via `SpawnEntity`:

| Member | Notes |
|---|---|
| `Health` / `MaxHealth` | Read off the entity's `health` watched-attribute tree. Zero if the entity has no health behavior. |
| `Saturation` | Read off the `hunger` watched-attribute tree. Zero if the entity has no hunger behavior. |
| `Attribute<T>(path)` | Generic typed read into the watched-attribute tree by path (e.g. `"hunger/currentsaturation"`, or a top-level key like `"tempStab"`). Returns `null`/`default` if the path does not resolve. |

### Teleporting and the chunk index

`TeleportTo` completes when the position has been applied and the engine has the player in the
target chunk: `Entity.InChunkIndex3d` is the index of that chunk, and the chunk's entity list
holds the player, so `EntitiesIn` finds it there. Since 0.16.0 that holds the moment the `await`
returns, with no wait to add.

It did not before, and the gap is the engine's, not a bug in the mod under test. The engine
brings an entity's chunk index in line with its position once a second
(`ServerSystemEntitySimulation.UpdateEvery1000ms`), and `TeleportTo` only moves the position.
Across a chunk border the index named the old chunk for 20 to 30 ticks (measured on 1.22.3),
and everything the engine centres on the player's entity chunk read it: random-tick candidates
around the player, for one, so a block placed right after the teleport got no random ticks
until the pass ran. A parity suite hit exactly that, on the joins that scattered the player
onto the far side of a chunk border.

`TeleportTo` now registers the entity in the target chunk itself, through the engine's own
`IWorldAccessor.UpdateEntityChunk` (the call `EntityPlayer.ChangeDimension` makes), before the
task completes. It costs one chunk lookup, a list removal and an insertion on the game thread:
no tick and no wait. Three edges:

- A teleport inside one chunk leaves the index and the chunk's entity list alone, as the
  engine's own pass does.
- When no chunk exists at the destination (a position above or below the world, or in a
  mini-dimension chunk nothing created), the engine has nothing to register the entity in, the
  index stays as it was and the task completes all the same.
- `RollbackWorld` has the same gap on the way back, and closes it the same way: the restore
  moves the joined players to their captured position while the reload discards the chunk
  objects they were listed in, so it lists them again in the reloaded chunks before the next
  scenario starts. `JoinPlayer` needs nothing: the engine registers the entity from its final,
  scattered position when it spawns it, so the returned player's index already matches.

A scenario that moves an entity by itself, through the engine's own `entity.TeleportTo` or by
writing its position, still gets the engine's once-a-second pass. Wait for the index
(`await World.Until(() => entity.InChunkIndex3d == chunkIndex)`) or register the entity with
`World.Api.World.UpdateEntityChunk(entity, chunkIndex)` before relying on anything chunk-centred.

### Reading and waiting on an entity's position

`World.PositionOf(entity)` returns a copy of the entity's server-side position, dimension
included. Reading `entity.Pos` yourself is not portable: 1.22 turned `Entity.Pos` and
`Entity.ServerPos` from fields into properties that share one instance, while before that they
were two instances with `ServerPos` the server-authoritative one, so the same test line is stale
on one version and does not load on the other. The copy is a snapshot both ways: writing to it
moves nothing, and the entity moving later does not change it.

`World.WaitForPosition(entity, arrived, timeoutTicks = 600)` is a thin layer over `Until`: it
polls `arrived` on that read once per tick, returns the position of the first tick where it held,
and throws `ScenarioTimeoutException` when the bound runs out. A predicate that throws faults the
task with its exception, as in `Until`. It exists for an entity that something else moves, such
as the engine's teleport of a creature or a mod re-homing it into another dimension, and the
predicate is where the dimension can be tested:

```csharp
Entity chicken = World.SpawnEntity("game:chicken-rooster", World.Spawn.Offset(3, 1, 0));
await World.Ticks(2);

// Whatever the mod under test does to send the chicken away happens here.
await World.ExecuteCommand("/mymod rehome chicken");

EntityPos arrival = await World.WaitForPosition(chicken, p => p.Dimension == 1);
Assert.Equal(1, arrival.Dimension);
```

Things to know:

- **It follows the reference you hold.** A mod that replaces the entity with a new instance is
  not followed; find the new one again, for example through `EntitiesIn`.
- **The first evaluation is on the tick after the call**, never before the method returns, so a
  position that already satisfies the predicate still costs one tick.
- **It sees a move the pass it happens in.** An engine teleport of a creature was seen one pass
  after the engine's callback (measured on 1.22.3), where `EntitiesIn` lists the entity in its new
  chunk only once the engine's once-a-second pass has re-indexed it (25 passes in the same
  measurement). A mod that registers the entity itself when it moves it, through the engine's
  `UpdateEntityChunk` as Manifold does, has no such lag: `EntitiesIn` answers right after
  `WaitForPosition`.
- **The position is read after the pass's own physics step**, so it is the exact landing spot
  only for an entity that is grounded or settled: a creature that lands on water or falls on
  arrival has already moved on when the tick is observed. Test for the dimension or a distance,
  not for an exact block, when that matters.
- **There is no `TeleportEntity` in Atlas.** The engine moves a non-player entity within a
  dimension (`Entity.TeleportTo`) but only a player across dimensions, so a dimension change of
  another entity belongs to the mod under test, which `WaitForPosition` then waits for.

### Teleporting and block callbacks

`TeleportTo` moves the player without the collision pass the server runs for a walking player,
so a mod's `Block` class sees two different things:

- `OnEntityCollide` **never fires**, wherever the player lands: inside the block, on top of it
  or beside it. A portal, or any block built on a collision callback, is not triggered by a
  teleport.
- `OnEntityInside` **fires on every tick** the player's box overlaps the block, including a
  block with no collision box. A pressure plate or a zone block built on `OnEntityInside` can
  be tested today: teleport onto it, `await World.Ticks(n)`, assert that it fired.

Measured with a probe block on 1.21.7, 1.22.3 and 1.22.7, with identical figures: a player
teleported onto a block with no collision box got one `OnEntityInside` call per tick (10 over
10 ticks, 20 over 20) and no `OnEntityCollide`. Teleported into a solid block it got the same
one call per tick and no collision call, and it stays inside, since nothing pushes it out.
Teleported on top of a solid block, it got neither. Assert "fired" or a lower bound rather
than an exact count: a server fork that throttles entity ticks by distance can change how
often the engine makes the call.

A `WalkTo` that moves the player through the server's own collision path, and so fires
`OnEntityCollide`, is planned and tracked in
[#169](https://github.com/Pixnop/Atlas/issues/169). Until it ships, a collision-triggered
block cannot be exercised through Atlas alone.

### Dropped items near a test player

A joined test player picks up dropped items like any other player, and it does so while the
scenario waits. A scenario that counts drops (what a block gave, what a creature dropped, what a
mod spawned) loses them to a player standing next to the spot. Stratum met it with a player
1.58 blocks from some dropped stones: the engine's pickup radius is 1.5, and a dropped item moves
a little before it rests.

What the engine does, read in the decompiled 1.21.7 and 1.22.7 and measured on 1.22.3 with one
player standing still:

- **The radius.** The player's `collectitems` behavior takes an item entity within 1.5 blocks of
  the player on X and Z, and within 1.5 blocks vertically of the middle of the body (about 0.9
  blocks above the feet for the default player). Items that rested within 1.5 blocks were taken
  and items that rested at 1.55 or more were not.
- **The delay.** On 1.22 a dropped item is collectable at once, unless a player dropped it, in
  which case it is after one second. On 1.21.7 every item entity is collectable one second after
  it spawns (measured: not before about 30 ticks).
- **The drift.** An item spawned without a velocity gets a small random one and slides before it
  rests. In the measurements an item placed 1.6 blocks away ended between 1.1 and 2.4 blocks
  away, and one placed 3 blocks away ended as near as 2.07. What counts is where the item is
  once it can be collected, not where it spawned.
- **The game mode.** Only spectator stops it. The default test player is in creative (the
  default play style is `creativebuilding`) and picked items up like a survival player, in every
  run on 1.22.3 and 1.22.7.
- **The collect mode.** `IServerPlayer.ItemCollectMode` is the setting a real client sends from
  its options. At `1` the behavior skips the player unless `Entity.Controls.Sneak` is set. A
  test player sends no setting, so it stays at `0`, and its `Controls.Sneak` is false.

What a scenario that counts drops should do, in the order to try:

1. **Keep the player away.** Teleport it at least 3 blocks from where the drops will rest, and
   further when the mod gives them a velocity. Check the distance once the drops have settled,
   not at the spawn.
2. **Or turn the pickup off for that player**, which leaves it where it is. Put the setting back
   afterwards, since the player outlives the scenario in a shared class world:

   ```csharp
   ITestPlayer player = await World.JoinPlayer("Counter");
   player.Player.ItemCollectMode = 1;   // collect only while sneaking; a test player never sneaks
   try
   {
       // spawn or provoke the drops, wait, count them
   }
   finally
   {
       player.Player.ItemCollectMode = 0;
   }
   ```

   With the mode at `1`, items 1.0 to 1.5 blocks from the player stayed on the ground on 1.21.7,
   1.22.3 and 1.22.7, and items within reach were taken once `player.Entity.Controls.Sneak` was
   true.
3. **Spectator mode also works** (`await player.ExecuteCommand("/gamemode spectator")`), but it
   makes the player a spectator for everything else the engine does with it.

An item that was picked up is in the player's inventory and no longer an entity, so a count of
item entities alone under-reports when the player did collect some. A `JoinPlayer` option that
turns pickup off is planned and is not in 0.16.0.

### Kicks and IsConnected

`ITestPlayer.IsConnected` is the first-class "was the player dropped by the server" signal:
it turns `false` once the server has removed the player (a mod-under-test kicking it via
`IServerPlayer.Disconnect`, a ban, or any other server-side removal). Test players never
leave on their own, so a `false` value always means the server ended the connection.

One caveat: kicks issued from a background thread (a common mod pattern, e.g. after an HTTP
check inside a PlayerJoin handler) settle a few ticks late. The off-thread kick crashes the
engine's own teardown halfway, and Atlas finishes that teardown on the game thread a couple
of ticks later; `IsConnected` reports the settled truth, not the in-flight state. So wait for
the state instead of asserting right after the kick:

```csharp
await World.Until(() => !player.IsConnected);
```

Once the drop has settled, the kicked player's socket slot and name claim are released, so
the scenario can rejoin under the same name.

### Player names

Two rules, both enforced with an actionable `AtlasSetupException` rather than a confusing
engine-side symptom:

- **Names must be unique within the world.** The server identifies accounts by a name-derived
  UID, so joining the same name twice would be treated as the same account reconnecting and kick
  the first player mid-scenario; Atlas rejects the duplicate up front instead. Note that the
  world is shared by every scenario in a class (see World lifecycle above), so a player joined by
  an earlier scenario still counts: reuse the `ITestPlayer` it got back (share it via a field),
  pick another name, or isolate the scenario with `[AtlasScenario(FreshWorld = true)]`. A
  rollback also frees names: players that joined after the snapshot was captured are removed
  by the rollback and can rejoin as brand-new players.
- **Names must satisfy the engine's rule**: letters, digits, underscores and dashes only, 16
  characters at most. The engine rejects anything else at the identification step, which
  surfaces as a join timeout; the diagnosis names this rule as the most likely cause.

Real network clients (as opposed to in-memory headless players) remain a separate, larger scope,
explored in a feasibility spike but not shipped (see the last section of
[[Client-Side Testing]]). What the server sends a headless test player is already assertable
without one, through `ITestPlayer.Client`.

## Cross-version scenarios

One build of a test assembly can run against several game installs: the `EngineCompat` shim
and the engine-assembly auto-staging preflight carry the prebuilt path, and the per-push
`prebuilt-cross-install` CI lane proves it (see [[Compatibility]]). Staging swaps the engine
assembly, it does not invent engine surface, so a scenario body meant to run on more than one
version has to stay inside what those versions share:

- **A member only the newer engine has still fails on the older one.** The assembly compiled
  against the newer dlls, so the failure arrives at run time as a `MissingMethodException`,
  not at build time.
- **Enum values are compile-time constants.** A scenario comparing against a member whose
  position shifted between versions reads the wrong value on the other line;
  `EnumClientState.Playing` is the known case, which is why Atlas's own join lifecycle
  resolves it from the loaded engine at run time instead of comparing against the constant.
- **Members that changed between field and property bind to one shape only.** `Entity.Pos` and
  `Entity.ServerPos` became properties in 1.22, so read a spawned entity's position through
  `SidedPos`, a property on every supported version, as Atlas itself does.

A scenario suite that only ever runs against one install can ignore all of this. Atlas's own
samples stay inside the shared surface because the cross-install lane runs them on both ends
of the matrix.

## Asserts

Atlas ships no custom assertion layer. Use standard xUnit `Assert` against whatever the query
surface returns.

## The Api escape hatch

`World.Api` exposes the raw `ICoreServerAPI` the embedded server is running. The query and
action surface above is deliberately small (YAGNI): anything Atlas does not model yet, reach
through `Api` directly, on the game thread, exactly like the rest of `IWorldSession`. Every
member of `IWorldSession`, including `Api`, is documented as running on the game thread; the
same rule applies to whatever you do through `Api`.

## Determinism notes

- Fixed seed plus superflat worldgen produces bit-identical worlds across runs, verified
  empirically during the feasibility spike.
- Tick *ordering* and resulting *world state* are reproducible because everything runs on a
  single game thread. Per-tick wall-clock timing inside a single `Process()` call is not
  bit-exact (it depends on `Config.TickTime` and per-system update intervals), so "wait N
  ticks" is reliable but "exactly N engine ticks of subsystem X fired in this window" is not
  guaranteed. For the entity simulation, `World.EntitySimulationTicks` gives the exact count (see
  Counting above).
