# Troubleshooting

## Where the server logs are

Every embedded server works in its own scratch data directory, holding the world save, the
staged mods and the server's own logs. It is created under the system temp path as
`<temp>/atlas/<guid>`, one per host, and the file worth opening first is
`<temp>/atlas/<guid>/Logs/server-main.log` (so `/tmp/atlas/<guid>/Logs/server-main.log` on
Linux). Atlas names the directory in its failure messages, and since 0.16.0 a failed scenario's
own output gives the log's path and lists the Error entries the engine logged since the boot (see
[[Boot Diagnostics]]). Everything Atlas cannot observe from outside lives in that log: the
engine's stop reason, the failing thread's stack, the mod loader's own report.

Since 0.9.1 the directory is swept when the host is released, but only when nothing argues for
keeping it: no scenario of the owning class failed, the host did not crash, and its game thread
joined within the teardown bound. A host is released when the next class takes over the process's
one live host, and the last one when the process exits. Anything red keeps its scratch
untouched, which is the point, since that log is the post-mortem trail the failure messages point
at. Set `ATLAS_KEEP_SCRATCH=1` to keep every scratch directory, green ones included, while
debugging.

### A green `dotnet test` run that leaves a directory behind

Under `dotnet test`, the last class's host is released when the test host process exits, and
vstest kills that process 100 ms after the session ends. Releasing a host takes about 0.9 s (the
gap between a scenario's pass line and the process exit, three runs on 1.22.3), so a green run can
leave that one directory behind, from about a megabyte (a flat world, one small mod) to several.
It is one directory per test project's run (each test project has its own test host), not one
per class, and it is not a failure: the class passed and nothing in it is evidence.

Set `VSTEST_TESTHOST_SHUTDOWN_TIMEOUT` to the number of milliseconds vstest should wait for the
test host to exit before killing it, for example `30000`:

```sh
VSTEST_TESTHOST_SHUTDOWN_TIMEOUT=30000 dotnet test
```

Measured on a sample project, three runs of `dotnet test` with a temp directory of their own left
one directory each without the variable and none with it. Atlas's own CI sets it, and
`ScratchHygieneTests` pins the result.

The variable has a cost, paid once per test project at the end of its run: vstest waits for that
project's test host to exit instead of killing it after 100 ms. Pulse measured the wait, from the
TRX timings of its test projects on 1.22.7, at 0.6 to 0.8 s with the variable against 0.1 s
without, which agrees with the 0.9 s above. It is per test project, not per class: the hosts of
earlier classes are released between classes whether the variable is set or not, so a suite of
many classes in one project pays it once.

The variable has to reach vstest itself, which is why it goes in the environment of the
`dotnet test` command. Measured with a one-class project on 1.22.3 and .NET SDK 10.0.111: 11 runs
without the variable each left a directory, and 11 runs with it in the shell left none. Passing
it as `dotnet test -e VSTEST_TESTHOST_SHUTDOWN_TIMEOUT=30000` left none in 3 runs. A
`.runsettings` file with the same value under `EnvironmentVariables` left a directory in each of
3 runs, as if nothing were set. The wall time of the whole `dotnet test` was 9.7 s with the
variable against 9.1 s without (medians of the 11 runs), so the wait cost about 0.6 s.

`atlas run`, `atlas run --parallel` and `atlas fixture` exit through the normal path and do not
need the variable: from 0.16.0 the workers of a parallel run and the `fixture` command sweep the
host they harvested when they exit, a failed class keeping its directory as before.

On CI the directory dies with the runner, so upload it as an artifact when a job fails; see
[[CI Recipes]] for the step Atlas's own workflow uses.

## NU1108 "Cycle detected" (project named after one of its own packages)

**Symptom**, on `dotnet restore` or `dotnet add package`:

```
error NU1108: Cycle detected.
  Pixnop.Atlas.XUnit -> Pixnop.Atlas.XUnit (>= 0.14.1).
```

or the same shape naming `Pixnop.Atlas`, `Pixnop.Atlas.Bridge`, or `xunit` instead, or, from
a bare `dotnet new xunit` run with no `-n` inside a folder named `Xunit`, before Atlas is
even added:

```
error NU1108: Cycle detected.
  Xunit -> xunit (>= 2.9.3).
```

`dotnet add package` can also print "A ProjectReference with the same name already exists"
alongside this error, not instead of it.

**Root cause**: a project's identity to NuGet is its name. A test project named
`Pixnop.Atlas.XUnit` (or `Pixnop.Atlas`, `Pixnop.Atlas.Bridge`, or `xunit`, or `Xunit`)
collides with the package of the same name in its own dependency graph, and restore reads
that as a cycle. `dotnet new` with no `-n` names the project after the current folder, so
a folder called `Xunit` is enough on its own to hit this, with no Atlas package involved yet.

**Fix**: rename the project to anything that is not the id of a package it references, for
example `MyMod.Tests`, or recreate it with `dotnet new xunit -n MyMod.Tests`. See
[[Getting Started]].

## MSB4006 circular dependency (mod and test project reference each other)

**Symptom**:

```
error MSB4006: There is a circular dependency in the target dependency graph involving target "_GenerateRestoreProjectPathWalk".
```

**Root cause**: the mod project and the test project hold a `ProjectReference` to each
other. This is an MSBuild target-graph cycle, not the NuGet package cycle above, but it
reads the same way to a newcomer.

**Fix**: the reference goes one way only, test project to mod project. Remove the
`ProjectReference` back from the mod to the tests. See [[Mod Staging]].

## NU1202 "is not compatible with net8.0" (or another non-net10.0 framework)

**Symptom**, on `dotnet restore` or `dotnet add package` (`Pixnop.Atlas.XUnit` 0.14.1 and
later), when the test project does not target `net10.0`: restore fails outright, with an
NU1202 error saying the package "is not compatible with net8.0" (or whichever framework the
project targets), and naming `net10.0` as the only framework it supports.

**Root cause**: `Pixnop.Atlas.XUnit`'s dependencies are declared for `net10.0` only, and
from 0.14.1 its packaged `build`/`buildTransitive` MSBuild targets are scoped to a
`net10.0` folder too. A project on any other framework can no longer install the package at
all.

**Fix**: target `net10.0` in the test project. The mod itself can stay on `net8.0`. See
[[Getting Started]].

## CS0246 "The type or namespace name 'Atlas' could not be found" after a clean install

**Symptom**: `dotnet add package Pixnop.Atlas.XUnit` (0.14.0 or earlier) succeeds with no
warning on a test project that does not target `net10.0`, but the build then fails with
`CS0246: The type or namespace name 'Atlas' could not be found` (also `AtlasScenarioBase`,
`AtlasScenario`).

**Root cause**: on 0.14.0 and earlier, `Pixnop.Atlas.XUnit` packs its `build` and
`buildTransitive` MSBuild targets at the package root with no framework folder, which NuGet
treats as compatible with any framework. Its dependencies are declared for `net10.0` only,
though, so on another framework the `net10.0` dependency group does not match and the
package installs with none of them: neither `Pixnop.Atlas` nor `Pixnop.Atlas.Bridge`
arrives, and restore prints nothing to say so.

**Fix**: target `net10.0` in the test project, or upgrade to `Pixnop.Atlas.XUnit` 0.14.1 or
later, which fails restore cleanly instead of silently (see the NU1202 entry above). See
[[Getting Started]].

## NU1102 "Unable to find package ... Nearest version: <a release candidate>" right after a release

For a few minutes after a version is published, NuGet's registration index can lag behind the
package files, and a restore that reads a warm HTTP cache still sees the previous version list:
it asks for the new version and is told the nearest one is the last release candidate. It was
seen right after 0.16.0 went out. Restore once without the HTTP cache:

```bash
dotnet restore --no-http-cache
```

If it still fails, the index has not caught up yet; wait a few minutes and try again.

## NU1107 / NU1608 version conflict for xunit.extensibility.core

**Symptom**, on `dotnet add package Pixnop.Atlas.XUnit`, with an older SDK template's xUnit
pins still in the project:

```
warn : NU1608: Detected package version outside of dependency constraint: xunit.core 2.5.3 requires xunit.extensibility.execution (= 2.5.3) but version xunit.extensibility.execution 2.9.3 was resolved.
error: NU1107: Version conflict detected for xunit.extensibility.core. Install/reference xunit.extensibility.core 2.9.3 directly to project ... to resolve this issue.
```

**Root cause**: the project's `xunit` package predates 2.9.3, which an older SDK's `dotnet
new xunit` template can still pin. `Pixnop.Atlas.XUnit` depends on
`xunit.extensibility.execution` 2.9.x, and NuGet cannot satisfy both constraints at once.

**Fix**: update `xunit`, `xunit.runner.visualstudio` and `Microsoft.NET.Test.Sdk` to
current versions (`xunit` 2.9.3 or newer). See [[Getting Started]].

## CS0433 ambiguous FactAttribute, or ATLAS001 (xUnit v3 is not supported)

**Symptom**, on a project built against the `xunit3` template or the `xunit.v3.*` packages,
once that project targets `net10.0`:

```
error CS0433: The type 'FactAttribute' exists in both 'xunit.core, Version=2.9.3.0, ...' and 'xunit.v3.core, Version=4.0.1.0, ...'
```

From 0.14.1, the same setup instead fails the build with `ATLAS001`, an Atlas-owned error
stating plainly that Atlas runs on xUnit v2 and the project is pulling xUnit v3, in place
of the ambiguity above. 0.14.0 and earlier only ever produce the `CS0433`.

The `xunit3` template defaults to `net8.0`, not `net10.0`. On that default framework,
adding `Pixnop.Atlas.XUnit` hits one of the errors above instead: the NU1202 entry on
0.14.1 and later, or, once a scenario uses Atlas, the CS0246 "'Atlas' could not be found"
entry on 0.14.0 and earlier. `CS0433` or `ATLAS001` only shows up once the project targets
`net10.0`.

**Root cause**: `Pixnop.Atlas.XUnit` is built on xUnit v2 extensibility
(`xunit.extensibility.execution` 2.9.x) and cannot run on xUnit v3's runtime. A project
that also references `xunit.v3.core` (directly, or through the `dotnet new xunit3`
template) ends up with both `FactAttribute` definitions in scope.

**Fix**: use the stock `dotnet new xunit` template (xUnit v2), not `xunit3`. If you already
ran `dotnet new xunit3` and want to convert the project in place rather than start over,
first set `<TargetFramework>` to `net10.0`: the `xunit3` template defaults to `net8.0`, and
`Pixnop.Atlas.XUnit` only installs on `net10.0` (see the NU1202 and CS0246 entries above).
Then swap the `xunit.v3.*` packages for `xunit`, `xunit.runner.visualstudio` and
`Microsoft.NET.Test.Sdk`, and also check `global.json`: the template writes `"test": {
"runner": "Microsoft.Testing.Platform" }` to it, and with that entry present `dotnet test`
on a v2 project fails with "global.json defines test runner to be
Microsoft.Testing.Platform. All projects must use that test runner." even after the csproj
is fixed. Delete that `test` entry from `global.json` (or delete the file if it holds
nothing else). The `<OutputType>Exe</OutputType>` the v3 scaffold leaves behind does not
need removing: it is harmless on its own, since the test SDK generates its own entry point
when the project has none. See [[Getting Started]].

## CS0103 "The name 'Assert' does not exist in the current context"

**Symptom**: the test project compiles everything except calls to `Assert`. If the project
is the mod itself rather than a separate test project, `dotnet test` also finds nothing to
run there once the code compiles.

**Root cause**, one of two:

- On `Pixnop.Atlas.XUnit` 0.14.0 and earlier, the package depends on `Pixnop.Atlas` and
  `xunit.extensibility.execution` only, not `xunit.assert`, so `Assert` is not in scope
  unless the project also references the `xunit` package directly.
- `Pixnop.Atlas.XUnit` was added to the mod's own project file instead of a separate test
  project. On 0.14.0 and earlier, on a `net10.0` mod project, the mod project has no xUnit
  test SDK at all, so `Assert` fails to compile. On a `net8.0` mod (Vintage Story 1.21), the
  package installs with none of its dependencies instead; see the CS0246 entry above.

**Fix**: for the first case, add `<PackageReference Include="xunit" ... />` to the project,
or upgrade to `Pixnop.Atlas.XUnit` 0.14.1 or later, which brings `xunit.assert` itself. For
the second, move `Pixnop.Atlas.XUnit` to its own test project as in [[Getting Started]]; it
never goes in the mod project. On 0.14.1 or later, on a `net10.0` mod project, the same
mistake compiles instead of failing: the package brings `xunit.assert` itself, so `Assert`
resolves in the mod project too, and `dotnet test` exits 0 having run nothing, since there
is no separate test project for it to discover. On a `net8.0` mod (Vintage Story 1.21), it
fails restore with `NU1202` instead; see the NU1202 entry above.

## CS0121 ambiguous Assert overloads, CS0436 type conflicts (xunit.assert.source projects)

**Symptom**, on a project that references the source-only `xunit.assert.source` package
instead of the compiled `xunit.assert`, once it also references `Pixnop.Atlas.XUnit` 0.14.1
or later:

```
error CS0121: The call is ambiguous between the following methods or properties: 'Xunit.Sdk.CollectionTrackerExtensions.AsTracker<T>(System.Collections.Generic.IEnumerable<T>)' and 'Xunit.Sdk.CollectionTrackerExtensions.AsTracker<T>(System.Collections.Generic.IEnumerable<T>?)'
warning CS0436: The type 'ArgumentFormatter' in '...\xunit.assert.source\2.9.3\contentFiles\cs\netstandard1.1\Asserts\Sdk\ArgumentFormatter.cs' conflicts with the imported type 'ArgumentFormatter' in 'xunit.assert, Version=2.9.3.0, Culture=neutral, PublicKeyToken=8d05b1bb7a6fdb6c'. Using the type defined in '...\ArgumentFormatter.cs'.
```

The warning appears for every `Assert` helper type the two packages both define, dozens of
them on a real project; the error only for the handful of overloads a nullable and a
non-nullable parameter both match.

**Root cause**: `xunit.assert.source` is xUnit's source-only Assert package: instead of
referencing a compiled `xunit.assert.dll`, it ships its `Assert` implementation as
`contentFiles`, compiled straight into the consuming project's own assembly. From 0.14.1,
`Pixnop.Atlas.XUnit` itself depends on the compiled `xunit.assert` (see the CS0103 entry
above, which is what made `Assert` resolve without the consumer adding anything). A project
that already used `xunit.assert.source` now gets both: its own compiled copy of `Assert` and
its helper types, and the compiled package's copy flowing in transitively through Atlas. The
compiler resolves each type to the one compiled from source (CS0436 says so directly), but a
few overloads that only differ by nullability become truly ambiguous between the two copies,
which is the CS0121.

**Fix**: keep the source package, and stop the compiled one from also flowing in by excluding
its build-relevant assets on a direct reference to it (Atlas's own dependency stays, since
`ExcludeAssets` here only changes what the *project* consumes from the package, not whether
NuGet restores it):

```xml
<PackageReference Include="xunit.assert" Version="2.9.3" ExcludeAssets="compile;runtime" />
```

See the CS0103 entry above for why 0.14.1 brings `xunit.assert` in at all.

## CS0246 "The type or namespace name 'Task' could not be found"

**Symptom**: a scenario method returning `Task` or `async Task` fails to compile with
`CS0246`.

**Root cause**: `System.Threading.Tasks` is not in scope, either because the project has
`<ImplicitUsings>` off, or a hand-written `using` list left it out.

**Fix**: add `using System.Threading.Tasks;` to the scenario file, or enable
`<ImplicitUsings>enable</ImplicitUsings>` in the csproj (the default from `dotnet new
xunit`). See [[Getting Started]].

## NETSDK1013 on a copied sample

**Symptom**, building or testing a `samples/Sample.Scenarios` folder copied out of an Atlas
clone on its own: `error NETSDK1013: The TargetFramework value '' was not recognized`.

**Root cause**: `Sample.Scenarios` has no `TargetFramework` of its own; it gets one from
the repository's `Directory.Build.props`, and it references Atlas's own source projects
rather than the NuGet package. Copied out on its own, it has neither.

**Fix**: don't copy the sample's `.csproj`. Copy its scenario `.cs` files into a project
made as in [[Getting Started]] step 1 instead, and reference `Pixnop.Atlas.XUnit` from
NuGet there as usual.

## AtlasSetupException

Thrown when Atlas cannot prepare the test environment. Common causes:

- **`VINTAGE_STORY` is unset, or does not point at the Vintage Story install directory (the
  one holding `VintagestoryLib.dll` next to `VintagestoryAPI.dll`).** Atlas needs this to
  locate the game's binaries and libraries for assembly resolution, and it probes for
  `VintagestoryLib.dll`, so an API-only folder fails the check.
- **`VintagestoryAPI.dll` is present in the test output without `VintagestoryAPI.pdb`.** The
  boot preflight fails fast because the game cannot initialize its logger without the pdb; see
  [the dedicated section below](#typeinitializationexception-in-loggerbase-at-server-boot-missing-vintagestoryapipdb)
  for the root cause and fixes.
- **A mod path in `[assembly: AtlasMods(...)]` (or `[AtlasWorld(Mods = ...)]`) does not
  resolve** to an existing folder, `.zip`, or `.dll` relative to the test assembly's output
  directory. `ModStager.Stage` names every missing path in the exception message. See
  [[Mod Staging]] for path resolution rules.
- **"Two mods would be staged under the same name 'net10.0'"** (0.16.0 and later): two of the
  mod paths end in the same file or folder name, typically two mod projects' build outputs,
  and staging would have merged them into one folder. The message names both source paths.
  Give each mod a folder of its own name, or reference the projects with `AtlasMod` and let the
  build stage each under its assembly name. See [[Mod Staging]], "One staging name per mod".
  The build-time counterpart, `ATLAS002`, is two `AtlasMod` references that share an assembly
  name. One mod listed twice, by its build output in `AtlasMods` and as a tagged reference, is
  not an error: the two copies get two names, and the game logs "Multiple mods share the mod ID"
  and loads one of them, which can be the one without the project's `assets/`. Keep the tag and
  drop the path.
- **Bridge staging copy failure.** `ModStager.StageBridge` wraps any file system failure
  (locked file, permissions, missing source) copying `AtlasBridge.dll` into the scratch mods
  folder, naming both the source and destination paths and carrying the underlying file
  system error as the inner exception.
- **"Bridge mod did not start"** or a mod loader rejection (bad `modinfo.json`, dependency
  resolution failure): the exception message includes the mod loader's own report, and the
  server's own log has the rest (see Where the server logs are above).
- **"... but the engine is running another build of its assembly" (since 0.15.1) or "... but
  the engine refused to load it: an assembly named 'X' is already loaded" (since 0.16.0)**: two
  builds of one mod identity (same assembly name and version) in one process, and the process
  binds one copy per identity. In the first the copy a `ProjectReference` put next to the test
  assembly won; in the second there is no such copy, two classes staged two builds, and the
  engine refused the one that came second. Give each build a project or a process of its own:
  see "Testing two builds of the same mod" in [[Mod Staging]].
- **"VintagestoryAPI.dll was already loaded ... before Atlas's staging preflight could run"**,
  typically on the first run after repointing `VINTAGE_STORY` at a different install. The test
  output carries its own copy of the engine assembly and Atlas re-stages it from whichever
  install `VINTAGE_STORY` names, but a copy already loaded into the process cannot be swapped,
  so the run fails instead of mixing two versions and dying later with a cryptic
  `TypeLoadException`. The message states which remedy applies: when Atlas managed to re-stage
  the file on disk, a plain re-run passes with no rebuild; otherwise rebuild the test project
  against this install. A one-shot script that runs each install exactly once cannot absorb
  that re-run, so pre-stage in a separate process instead, with `atlas stage <dir-or-dll>`
  (see [[CLI]]) ahead of the `--no-build` test run. Background:
  [Multi-install runs](Compatibility#multi-install-runs-no-rebuild-needed).
- **Two hosts requested concurrently**: `HostRegistry.GetOrCreateAsync` throws this if a
  second scenario class tries to get a host while one is already in flight. This should only
  happen if `[assembly: CollectionBehavior(DisableTestParallelization = true)]` is missing;
  see the one-live-server section below.
- **"Test player 'X' did not finish joining the world"**: the server rejected the synthetic
  join. Most likely the player name breaks the engine's rule (letters, digits, underscores and
  dashes only, **16 characters at most** - the number one cause in practice); otherwise a game
  network-version drift relative to the Atlas build. The server's own log (in the scratch data
  path named by the message) states the exact reason.
- **"A test player named 'X' already joined this class's world"**: the class host's world is
  shared by every scenario in the class, and a player joined by an earlier scenario is still
  connected. Reuse that `ITestPlayer` (share it via a field), join under a different name
  (several players per world are supported), or isolate the scenario with
  `[AtlasScenario(FreshWorld = true)]`.

## TypeInitializationException in LoggerBase at server boot (missing VintagestoryAPI.pdb)

**Symptom** (on Atlas versions without the preflight): every scenario fails during the first
server boot with

```
TypeInitializationException: The type initializer for 'Vintagestory.API.Common.LoggerBase' threw an exception.
 ---> NullReferenceException
```

surfacing from `ServerHost.ConfigureEngineStatics` (the first `ServerLogger` construction).
Current Atlas versions detect the condition up front and throw an `AtlasSetupException`
naming the offending directory instead.

**Root cause** (verified by decompiling Vintage Story 1.22.0): `LoggerBase`'s static
constructor deliberately throws a dummy exception and derives its `SourcePath` from
`new StackTrace(e, fNeedFileInfo: true).GetFrame(0).GetFileName()`. That file name only
exists when the pdb sits next to the **loaded** `VintagestoryAPI.dll`; without it,
`GetFileName()` returns `null` and the subsequent `.Split(...)` throws. A
`VintagestoryAPI.dll` copy in your test output wins default assembly probing over the game
install's copy, so if that copy shipped without `VintagestoryAPI.pdb`, the boot dies.

**How you get there**: a vendored dll (checked into the repo without its pdb), a custom copy
step, or a `<Reference>` whose HintPath points at a location holding only the dll. A plain
`<Reference>` with a HintPath into the game install is safe - MSBuild copies related files
(pdb, xml) along with the dll.

**Fix**, either:

- ship the **matching** `VintagestoryAPI.pdb` next to the dll (it must be the pdb produced
  with that exact dll - a pdb from a different game version has the wrong debug GUID and the
  crash comes back), or
- stop copying the dll (`<Private>false</Private>` on the reference) so probing falls through
  to Atlas's resolve hook, which loads the game install's copy with its pdb beside it.

`Atlas.E2E.targets` (shipped `buildTransitive` in the NuGet package) also emits a build
warning when it sees `VintagestoryAPI.dll` land in the output directory without its pdb.

## MissingMethodException (often inside Newtonsoft.Json or ServerConfig code)

If you installed `Pixnop.Atlas.XUnit` from NuGet, this almost always means `VINTAGE_STORY` was
unset at build time: the package's `buildTransitive` target needs it to find the game's own
`Newtonsoft.Json.dll` and copy it over the test SDK's transitive copy. For NuGet consumers
this target runs automatically, no `<Import>` needed; set `VINTAGE_STORY` and rebuild.

If you are building Atlas **from source** instead (a `ProjectReference` rather than a
`PackageReference`), the `buildTransitive` packaging step never runs, so you additionally need
`<Import Project=".../build/Atlas.E2E.targets" />` in the test project. Verify
`$(VintageStoryPath)` resolves (it defaults from the `VINTAGE_STORY` environment variable),
add the import if missing, rebuild, and re-run. See [[Getting Started]].

## VINTAGE_STORY unset

Both the build (compiling against `VintagestoryAPI.dll`) and the test run (booting the
embedded server) need this environment variable. Set it once in your shell profile or CI
environment to the install directory, the one holding `VintagestoryLib.dll` next to
`VintagestoryAPI.dll`:

```sh
export VINTAGE_STORY=/opt/vintagestory
```

## ScenarioTimeoutException vs ServerCrashedException

- **`ScenarioTimeoutException`**: thrown either by `World.Until(...)` when `timeoutTicks`
  elapses (tick-based, carries `TicksWaited`), or by the off-thread `Watchdog` when
  `TimeoutMs` elapses (wall-clock, independent of the server's own ticking). In the watchdog
  case, `HostRegistry.MarkDead` also marks the class host dead, since the game thread may
  still be running the abandoned scenario.
- **`ServerCrashedException`**: thrown when the embedded server itself dies mid-scenario. The
  original crash is captured as the exception's inner exception and rethrown into the owning
  xUnit test; the class host is marked dead the same way, so remaining scenarios in the class
  fail fast with a clear message rather than cascading into opaque timeouts.

Since 0.16.1, `ServerCrashedException` is also what every scenario of a class gets after the
class's first boot failed (a strict boot diagnostics failure, a mod path that does not exist):
the first scenario sees the boot's own exception, the others fail at once with a message that
says the class did not boot and repeats the failure, and the boot's exception is the inner
exception. The class is not booted again, so one boot's scratch folder is kept instead of one
per scenario. See [[Boot Diagnostics]].

Since 0.9.0, `ServerCrashedException` also covers ENGINE-initiated shutdowns. When the
engine stops itself (its reaction to an unhandled exception in one of its own server
threads: "Caught unhandled exception in thread '...'", stop reason "Exception during
Process"), `ServerMain.Process()` becomes a silent sleep loop; earlier Atlas versions spun
on it forever, so any engine crash surfaced as a `TimeoutMs` hang instead of a red test.
The game-thread pump now notices the engine's stop, faults pending tick waiters with the
real cause, and fails the scenario promptly with a `ServerCrashedException` whose message
points at the server's own logs (`server-main.log` in the scenario's scratch data path):
the engine keeps the stop reason and the failing thread's stack only there, so that log is
where the diagnosis lives. Atlas's own stop paths are unaffected: they cancel the pump
before ever calling the engine's `Stop`.

A watchdog timeout on a scenario that is simply long (it waits for thousands of ticks) means
the 60-second default is too small, not that the server is stuck: raise `TimeoutMs`, see Long
scenarios in [[Writing Scenarios]]. The exception's message says so: it gives the value in force
and names `TimeoutMs` on `[AtlasScenario]` and `[AtlasTheory]`. `World.Until` keeps its own bound
in ticks (`timeoutTicks`, 600 by default, about 20 seconds) whatever `TimeoutMs` says, so a scenario
that waits on a long `Until` fails with `Until predicate still false after 600 ticks (timeoutTicks
is 600; pass a larger value to wait longer)` long before its watchdog. The parenthesis names the
parameter to raise; it is there from 0.16.1.

The watchdog failure is reported with the time the scenario ran, about `TimeoutMs`, since 0.16.0.
Earlier builds, the 0.16.0 pre-releases included, reported 1 ms in the console and the TRX
although the scenario ran for its whole limit, because xUnit records a duration of 0 for a test
whose invocation threw and the VSTest adapter shows 0 as 1 ms. The scenario that fails at once
through the abandoned host after it really takes no time and does read 1 ms.

## A mod fails to bind its port, on some runs only

**Symptom**: every scenario of a class fails, the mod logged an error such as "could not
bind" at boot, and the same suite is green on the next run. The port is one frozen in a data
file seeded with `[AtlasDataFiles]`.

**Cause**: the port sits in the operating system's ephemeral range, and the test platform
took it for its own socket on that run. Keep fixture ports below 32768; see Ports frozen in
a data file in [[Writing Scenarios]]. The mod's error is in the server log
(`<temp>/atlas/<guid>/Logs/server-main.log`), not in the failing scenarios' output.

## An open connection to cdn.vintagestory.at, and boots without internet

The first time a server boots in a test host process, the engine downloads its mod blocklist,
`https://cdn.vintagestory.at/api/blockedmods.json` (checked on 1.21.7, 1.22.3 and 1.22.7; the
server config's `DisableModSafetyCheck` is what skips it, and Atlas leaves it at the engine's
default). The list is kept in a static, so later boots in the same process (other classes,
recycles, rollbacks, restarts) do not fetch again.

- **What you see.** `ss -tnp` shows an established TCP connection from the test host to a
  public address on port 443 (`cdn.vintagestory.at` resolves into BunnyCDN's range). The
  engine's HTTP client keeps it pooled: in a measured run it opened at the start of the test
  host and closed after about 75 seconds. It is a plain `GET`, nothing from your tests goes
  out.
- **Without internet** (a sandboxed or air-gapped runner), the first boot waits for that
  request. Each attempt gives up after 10 seconds, three attempts on 1.22 and two on 1.21: on
  a network that drops packets the first boot took 37 seconds instead of 7 on 1.22.3, and 26
  instead of 6 on 1.21.7. The engine logs `Could not get blocked mods from api` at `Warning`
  once per attempt, those entries are in `World.BootDiagnostics`, and a class with
  `StrictBootDiagnostics = true` fails on them (the first class of the process only, since
  the later boots do not fetch). Allow the entry on such a machine:
  `[AtlasAllowBootDiagnostic("^Could not get blocked mods from api", Level = "Warning")]` on
  the class or the assembly, see [[Boot Diagnostics]].

## The VS shutdown NRE flake

Vintage Story (confirmed on 1.22.2 and 1.22.3) has a known shutdown flake in the embedded
server: it occasionally throws a `NullReferenceException` from `ServerSystemMonitor.Dispose()`
while tearing down. Atlas catches and swallows this specific failure at teardown; it does not
affect scenario results and is not something a test author needs to work around. It is an
engine bug, reported upstream as
[VintageStory-Issues#9798](https://github.com/anegostudios/VintageStory-Issues/issues/9798);
Atlas tracked the investigation as [issue #8](https://github.com/Pixnop/Atlas/issues/8).

The swallow is instrumented rather than silent: when it happens, the run's stderr carries

```
[Atlas] server.Dispose() threw the known Vintage Story shutdown NRE (issue #8): ...
```

followed by the stack. The suspected trigger is a previous class host whose game thread never
exited within the join bound (its late teardown nulls process-wide engine statics under the
next host); that case is logged too, as an
`[Atlas] game thread did not exit within ...s and was abandoned` warning on stderr, so an
occurrence of the NRE can be correlated back to the abandoned teardown that likely caused it.

## Scenario hangs instead of failing

`await World.Until(...)` timeouts are tick-based, which only elapses while the server is
actually ticking. If the server itself is stuck, the scenario's `TimeoutMs` watchdog (default
60 seconds of wall-clock time, set via `[AtlasScenario(TimeoutMs = ...)]`) is what actually
fails the test. If a run hangs for substantially longer than that, check for a
`ConfigureAwait(false)` in the scenario body: it detaches the continuation from the game
thread's queue, which can produce hangs that the watchdog cannot observe correctly because
the continuation itself never reaches the awaited task in the expected way. See
[[Writing Scenarios]] for the full game-thread rule.

## One-live-server violations

Atlas hosts at most one live server per process. If a second scenario class requests a host
while another is still in flight, `HostRegistry.GetOrCreateAsync` throws `AtlasSetupException`
with a message pointing at the missing
`[assembly: CollectionBehavior(DisableTestParallelization = true)]` declaration. This
attribute is required in every Atlas test assembly; without it, xUnit may attempt to run
scenario classes concurrently, which Atlas cannot support (see [[Architecture]] for why:
the embedded server relies on process-wide statics).
