# Mod Staging

## The three forms

`ModStager` accepts exactly what the game's own mod loader accepts:

- **Folder**: a directory laid out like a mod (with `modinfo.json`), copied recursively into
  the staging directory.
- **Zip**: a `.zip` archive, copied as-is; the game's mod loader unpacks it like any other zip
  mod.
- **Dll**: a compiled mod assembly, copied as-is.

Paths can point at any of the three; Atlas resolves each one, verifies it exists, and copies
it into a scratch staging folder that the embedded server loads mods from.

Staging covers the mod files themselves. Files a mod expects to *read* at startup (most
commonly a `ModConfig/*.json` consumed by `api.LoadModConfig` in `StartServerSide`) are
seeded separately, with `[AtlasDataFiles]`: see the attribute reference in
[[Writing Scenarios]].

## AtlasMods path resolution

Paths declared via `[assembly: AtlasMods(...)]` or `[AtlasWorld(Mods = ...)]` are resolved
**relative to the test assembly's own output directory**, not the source tree. If your mod
lives at `samples/SampleMod` and your test assembly builds to
`samples/Sample.Scenarios/bin/Debug/net10.0/`, the path is `"../../../../SampleMod"` (up
through `net10.0`, the configuration folder, `bin`, and the project folder, then down into
the mod).

If a path does not resolve to an existing folder, `.zip`, or `.dll`, `ModStager.Stage` throws
`AtlasSetupException` naming every missing path. See [[Troubleshooting]].

### One staging name per mod

A mod is staged under the last segment of its path: `bin/Debug/net10.0` is staged as
`net10.0`, `mods/MyMod.dll` as `MyMod.dll`. Two different sources with the same name used to be
copied over each other into one folder, and the game then found two dlls with a `ModSystem` in
it and refused both with an error that said nothing about staging. Since 0.16.0, Atlas checks
every name before it copies anything and throws `AtlasSetupException` naming the colliding name
and both source paths:

```
Two mods would be staged under the same name 'net10.0': '/src/ModA/bin/Debug/net10.0' and
'/src/ModB/bin/Debug/net10.0'. ...
```

The usual way to hit it is two mod projects whose build outputs are both listed in `AtlasMods`.
Give each mod a folder of its own name (copy each build output to `atlas-mods/<modname>` in a
build step, and list those), or tag a `ProjectReference` with `AtlasMod` and let the sugar below
do it. The same path listed twice, say from `AtlasMods` and from the generated manifest, is one
mod and not a collision. Names compare like the file system does: case-sensitive on Linux, not
on Windows and macOS.

Never list a dependency dll (a shared library your mod references but that carries no
`ModSystem` of its own) as its own entry in `AtlasMods`. `ModStager.Stage` copies only the
path you gave it, not whatever sits next to it in the build output, so a lone dependency dll
lands in the staging root on its own and the game's mod loader rejects it: `<path> declared
as code mod, but there are no .dll files that contain at least one ModSystem or has a ModInfo
attribute`, fatal under `[AtlasWorld(StrictBootDiagnostics = true)]`.

Stage the mod and its dependency together as a folder mod instead: a folder holding
`modinfo.json`, the mod's own `.dll` and the dependency `.dll` side by side, with that folder
listed once in `AtlasMods`. The loader accepts a dll with no `ModSystem` of its own as long as
it sits in a code mod folder alongside one that has one. From 0.16.1 Atlas also checks that such
a library is the same build as the one the process runs, see
[The libraries beside a folder mod](#the-libraries-beside-a-folder-mod).

The `modinfo.json` is not optional there. For a folder or `.zip` mod the game reads only that
file: without it the mod fails to load with `Missing modinfo.json`, and a `[ModInfo]`
attribute in the dll is not consulted (the attribute is read only for a bare `.dll` staged on
its own). The mod id the game uses is then the one in `modinfo.json`, so if your released
`modinfo.json` and your `[ModInfo]` attribute disagree, a folder-staged test runs under the
json's id, the same as players do.

## The MSBuild sugar: ProjectReference + AtlasMod=true

Hand-writing a relative path gets fragile as soon as build configuration or output layout
changes. If your mod-under-test is a project in the same solution, tag the `ProjectReference`
instead:

```xml
<ProjectReference Include="../MyMod/MyMod.csproj">
  <AtlasMod>true</AtlasMod>
</ProjectReference>
```

This `ProjectReference` goes in the test project, pointing at the mod project. Do not add
one back from the mod project to the tests: MSBuild reads that as a circular dependency and
restore fails with `MSB4006`. See [[Troubleshooting]].

`Pixnop.Atlas.XUnit` ships a `buildTransitive` MSBuild target (`WriteAtlasModManifest`,
defined in `build/Atlas.E2E.targets`) that runs automatically on every build of every package
consumer. It reads `_ResolvedProjectReferencePaths` (the item MSBuild produces after
resolving each `ProjectReference` to its actual build output) filtered to entries whose
`AtlasMod` metadata is `true`, and writes one absolute path per tagged reference into
`atlas-mods.generated.txt`, directly in `$(TargetDir)` next to the test assembly. What that path
is depends on the kind of mod.

### Folder mod or dll mod

A tagged reference is a **folder mod** when a `modinfo.json` sits in the referenced project's
build output or next to its project file. Any other tagged reference is a **dll mod**: the
manifest gets the resolved dll path, as before, and nothing else from the project is staged with
it. A dll mod is one whose identity comes from an assembly-level `[ModInfo]` attribute. A mod
with a `modinfo.json` must be a folder mod, because the game reads that file only for a folder
or a zip, never beside a bare dll.

### How a folder mod is staged

The target assembles each folder mod as `$(TargetDir)atlas-mods/<name>/`, where `<name>` is the
referenced project's assembly name (its dll file name without the extension), and the manifest
lists that folder. Two layers go in, in this order:

1. The referenced project's whole build output, subfolders included, without the `dll`, `pdb` and
   `xml` files of the other tagged mods (see below).
2. The project folder's `assets/` folder and its `modinfo.json`, copied over the first layer.

**The project wins.** When a file exists in both layers, the project folder's copy is the one
staged. A file only the build output has, such as an asset a build step generates, is kept. The
project folder is read whether or not the csproj also copies `assets/` to the build output, so a
mod can keep `assets/` at its project root, the layout most mod templates use, and the sugar
still stages it. Only `assets/` and `modinfo.json` next to the project file are read: assets that
live elsewhere in the repository are not found.

The folder is deleted and rebuilt on every build, so a file removed from the project does not
linger in the staged copy. The first layer is what the sugar staged before 0.16.0, the build
output folder itself.

A mod built on another tagged mod, with a plain `ProjectReference` and no `Private="false"`, has
the other mod's dll in its build output. The other mod is staged as a mod of its own, and two mod
dlls in one folder make the game refuse the folder, so the first layer leaves out the top-level
`dll`, `pdb` and `xml` files named after any other tagged reference. A dependency that is not
tagged, a plain library, stays in the output and is staged with the mod.

Naming the folder after the assembly is what keeps two mods apart. Every mod project builds into
a folder with the same name (`net10.0`), so staging the build outputs themselves merged them into
one. The assembly name is different for each mod and does not change between configurations, so
`atlas-mods/<name>` is also a fixed path you can list in `[AtlasWorld(Mods = ...)]` for a class
that needs one of the mods on its own, relative to the test assembly like every other path:

```csharp
[AtlasWorld(ExcludeAssemblyMods = true, Mods = new[] { "atlas-mods/MyMod" })]
```

The project stays tagged: the tag is what assembles the folder. With `ExcludeAssemblyMods = true`
the class stages only the paths it lists, so the mod is staged once.

Two tagged folder mods with the same assembly name would share one staged folder. That is the
same merge, so the build fails with `ATLAS002`, naming the assembly name and the project files
that share it. Give each mod project its own `AssemblyName`.

### What the sugar does not cover

- A mod project with no `modinfo.json` is a dll mod, so its `assets/` folder is not staged. Add
  the `modinfo.json` and the mod becomes a folder mod.
- A mod project that builds into its own project folder (`OutputPath` set to `.`) would have its
  sources and `obj/` copied as the first layer. Keep the build output in `bin/`.
- The target has run on Linux only. Paths go through `NormalizePath` and `NormalizeDirectory`,
  and the staged folder name has no trailing separator in the manifest, but a Windows run has
  not been checked.
- Multi-targeting needs nothing of its own in this target. It runs in each inner pass of the
  test project, resolves the reference to the matching build output (a mod project that
  multi-targets is fine) and stages under that pass's own `$(TargetDir)`. It has been run on
  throwaway projects with a mod project building `net8.0` and `net10.0`, and with a test project
  listing two frameworks: each inner pass staged the mod from the output its framework resolves
  to, under its own output folder.
- A hand-written target that stages each mod under `atlas-mods/<name>` (Manifold had one) can be
  deleted. Leaving it in place also works: it uses the same layout, runs after this target and
  writes the same manifest lines, and its copy of the mod's dll and `modinfo.json` lands in a
  folder this target has already filled with the rest of the build output and the project's
  `assets/`. Manifold's own scenario suite (118 scenarios when 0.16 was tested, on 1.22.3 and
  1.22.7) passes both ways, with its five hand-written targets kept and with them deleted. A
  hand-written target that copies `modinfo.json` from the build output fails for a mod that keeps
  it at the project root only, which this target handles.
- A mod listed twice, by its build output in `[assembly: AtlasMods(...)]` and as a tagged
  `ProjectReference`, is staged under two names (`net10.0` and `atlas-mods/<name>`), which are two
  copies of one mod id. The game logs `Multiple mods share the mod ID` and loads only one, which
  can be the raw build output without the project's `assets/`. Reach each mod one way.
- The folder of a reference that is no longer tagged, or whose assembly name changed, is not
  removed: only the folders of the currently tagged references are rebuilt. The manifest does not
  list it, so it is not staged, but a path to it in `[AtlasWorld(Mods = ...)]` keeps resolving to
  the old content until you delete `atlas-mods/<name>` or the output folder.

### Ordering: attribute paths, then manifest paths

`AttributeMapper.Map` reads `atlas-mods.generated.txt` when present and appends its paths
*after* any paths declared via `[assembly: AtlasMods(...)]` or `[AtlasWorld(Mods = ...)]`.
Both sources are staged the same way; the ordering only matters if your mod loader cares
about dependency-sort input order, which in practice it does not since the game's own
dependency resolution reorders mods regardless.

### Stale-file semantics

The manifest is written with `WriteLinesToFile(Overwrite=true)`, so re-builds do not append
stale entries, and each folder mod's staged folder is rebuilt from scratch as described above.
If no `ProjectReference` carries `AtlasMod=true` in the current build (for example, after
removing the metadata), any leftover manifest from a previous build is deleted rather than left
behind with outdated content. This always-run write/delete pair is
deliberate: with no `Inputs`/`Outputs` declared on the target, there is no up-to-date skip, so
the stale-manifest cleanup is reliable on incremental builds. The cost is a cheap no-op (a few
item transforms and `Exists` checks, no file glob) when no reference is a folder mod, which is
the common case for most consumers of the package. A tagged folder mod pays one copy of its build output and assets
per build for the same reason.

The target is gated on `'$(TargetFramework)' != ''` so it only runs on the inner per-TFM
passes of a multi-targeting build, where `$(TargetDir)` is actually meaningful.

## Why the bridge is staged separately

`AtlasBridge.dll` (the harness `ModSystem` that captures `ICoreServerAPI` and hands it to the
engine, see [[Architecture]]) is staged through a separate code path, `ModStager.StageBridge`,
rather than being folded into the general `Stage` call used for mods-under-test:

- It is always exactly one file, known at build time, never user-supplied, so it does not
  need the folder/zip/dll dispatch that user mod paths do.
- Its staging failures are diagnostically distinct from a missing mod path: a failed bridge
  copy means Atlas itself cannot function (no way to reach `ICoreServerAPI`), not that the
  user mistyped a path. `StageBridge` wraps file system failures (locked file, permissions,
  missing source) in `AtlasSetupException`, naming both the source and destination and
  carrying the file system error as the inner exception, so the failure reads as a setup
  problem rather than an opaque host crash.

## Testing two builds of the same mod

A version-compat suite loads a world saved by one build of a mod with a different build, in
both directions (for example, a world the published release wrote, loaded by the current dev
build, and back). This runs into a staging trap that has nothing to do with paths: two builds
of the same mod usually share one assembly identity, since most mods do not bump
`AssemblyVersion` on every build, and the .NET process binds an assembly identity to a single
loaded copy for its whole lifetime. Whichever copy the process loads first is what every
scenario in that process runs against, silently, even a scenario written to exercise the
other build.

Never `ProjectReference` one build while staging another in the same test project. Any
`ProjectReference` to the mod copies its build output next to the test assembly, whether or
not it carries `AtlasMod=true` (above), so a reference added only to use the mod's packet
types in assertions falls into the same trap. Staging a different build of the same identity
alongside it does not give a scenario two builds to choose between: every scenario gets
whichever copy bound first, and that can be the one next to the test assembly rather than
the one that was staged.

The rule is one test project per staged build:

- The project for the published release stages it (the zip or extracted folder via
  `[assembly: AtlasMods(...)]`) and has no `ProjectReference` to the mod at all.
- The project for the dev build stages it (`ProjectReference` plus `AtlasMod=true`) and never
  lists the release.
- In each project, a builder scenario, an ordinary scenario run with `atlas fixture` (see
  [[CLI]]), writes the fixture world from that project's build, and a verifier scenario boots
  the fixture the *other* build wrote, through `[AtlasWorld(SaveFile = ...)]`.

A builder and a verifier that stage the same build can share a project, so a two-way suite
needs two projects at minimum. Splitting builders from verifiers into four is fine when you
want each project to keep one job; what may not be shared is a project between the two
builds. The order comes from the CI steps, not from the project split: each fixture is built
as its own step, ahead of the verifier that reads it. See [[CI Recipes]] for the sequence.

From 0.15.1, when the engine loaded a different build of a mod than the one Atlas staged, the
boot fails with a clear error instead of running silently against the wrong build. The project
split above is still what keeps a suite from tripping it.

### The second build the engine refuses

The same trap has a second shape, with no `ProjectReference` at all: two builds staged from two
folders in one test run. The first build the process loads is the only one it can bind, so the
engine refuses the second with `Could not load file or assembly '<name>, Version=...'. Assembly
with same name is already loaded`, logs it as an error, and boots on without the mod. Until
0.16.0 that boot was green and the scenario failed on whatever the mod's absence caused, with
nothing pointing at the cause (measured on 1.21.7, 1.22.3 and 1.22.7).

Since 0.16.0 Atlas reads that error: a staged mod the engine left out, whose dll the engine
reported as refused for an assembly of the same name already loaded under another build, fails
the boot with an `AtlasSetupException` naming the staged file (the path you gave), the assembly
already loaded (its path and MVID) and this page. Only that refusal is treated so. A staged mod
that is absent for any other reason (a dll with no `ModSystem`, a dependency dll staged on its
own, see above) boots as before, and its own error stays in `World.BootDiagnostics`; see
[[Boot Diagnostics]].

### The libraries beside a folder mod

A folder or zip mod usually ships libraries next to its dll: a `Shared.dll` the mod references,
say. The engine picks one dll as the mod's code, the one with the `ModSystem`, and loads every
other dll at the root of the folder or zip as well, when it loads the mod, whether the mod uses it
or not. The engine asks for the staged file, and the runtime hands back the copy of that name
that sits next to the test assembly, if there is one. A stale `Shared.dll` in the staged folder,
with a fresh one next to the test assembly, therefore passed unseen up to 0.16.0: the mod's own
line read `verified` while the process ran the other library.

Since 0.16.1, once the mod's own dll has verified, every other dll at the root of the folder or
zip is compared, by module version id, with the assembly of its name the process holds, and each
one gets a line of its own, a library the mod never uses included:

```
[Atlas] staged mod 'nimbus' for My.Scenarios.PlayerScenarios: dependency 'Nimbus.Shared' verified (MVID ..., loaded from '<path>')
```

A different build fails the boot with an `AtlasSetupException` that names the staged file (the
path you gave), the path the process loaded and both ids. The cure is the one above: stage the
build output the test project itself references, not a copy from an earlier build.

The check tells which build runs, not whether it is current. When the test project does not
reference a library, the process holds no other copy of it: the staged copy is compared with
itself and reads `verified`, with its own module version id, even when it is a stale build. The
line still tells you which build ran, so compare its id with your build output if in doubt, and
keep the staged folder current at the staging step (an `AtlasMod` `ProjectReference` stages the
project's build output).

Two kinds of library are not compared, and neither is a failure. A library the process does not
hold at that point is a fallback, not the outcome for an unused library, since the engine loads
those too: Atlas loads nothing to check it, so its line says
`dependency '<name>' skipped, not loaded when the world was ready`. A library the game ships
itself, meaning an assembly of that name in the install's root or `Lib` folder or in the .NET
runtime's folder, is skipped without a line: the game binds its own copy before it looks in any
mod folder, in the real game too, so your copy of it was never the one that ran (a mod built
without `Private=false` on its game references ships copies of them, and a stale one is harmless
for the libraries in those folders). The three game mods in the install's `Mods` folder
(`VSEssentials`, `VSSurvivalMod`, `VSCreativeMod`) are not in that list: a mod that ships another
build of one than the process holds (the copy in the test bin, say) fails the boot like any other
library, and in the real game such a mod meets the engine's same-name refusal.

A library only the mod ships (not the game's, not the test project's) is verified against the
staged file itself, so a suite with a folder mod that ships many of them prints one line each at
every boot, with the earlier-boot note after the first class. Only the prefix of the line and
`verified (MVID ..., loaded from` are stable: the earlier-boot note goes inside the closing
parenthesis, so match on those and not on the end of the line.

### Two builds in one project, with `atlas run --parallel`

The runtime binds one copy per assembly identity per *process*, not per test project. Two classes
that stage two builds of the same mod can therefore share a project when they run in different
processes, and `atlas run <dll> --parallel` starts one worker process per class (see [[CLI]]):
each class binds the build it staged.

The layout is the project split's, minus the split. Build both, reference neither as an
assembly: a referenced build lands next to the test assembly and wins the binding for any staged
file of that identity. A released zip or folder needs no project at all, since it is staged by
path.

```xml
<ItemGroup>
  <ProjectReference Include="../MyMod.Release/MyMod.Release.csproj"
                    ReferenceOutputAssembly="false" OutputItemType="ReleaseBuild" />
  <ProjectReference Include="../MyMod/MyMod.csproj"
                    ReferenceOutputAssembly="false" OutputItemType="DevBuild" />
</ItemGroup>

<Target Name="CopyModBuilds" AfterTargets="Build">
  <Copy SourceFiles="@(ReleaseBuild)" DestinationFolder="$(OutDir)build-release" />
  <Copy SourceFiles="@(DevBuild)" DestinationFolder="$(OutDir)build-dev" />
</Target>
```

```csharp
[AtlasWorld(Mods = ["build-release/MyMod.dll"], ExcludeAssemblyMods = true)]
public class ReleaseBuildScenarios : AtlasScenarioBase { /* ... */ }

[AtlasWorld(Mods = ["build-dev/MyMod.dll"], ExcludeAssemblyMods = true)]
public class DevBuildScenarios : AtlasScenarioBase { /* ... */ }
```

```sh
atlas run bin/Release/net10.0/MyMod.Compat.dll --parallel
```

`ExcludeAssemblyMods = true` keeps whatever the assembly stages for every class (an
`[assembly: AtlasMods]` path, a tagged reference) out of these two hosts, so the only copy of the
identity a host sees is its own. A mod project tagged `AtlasMod=true` is that reference: leave
the tag off here.

Measured on 1.21.7, 1.22.3 and 1.22.7 with two classes staging the two builds of one fixture mod
(Atlas's own `tests/Atlas.TwoBuilds.Scenarios`, which its engine suite runs in both modes to keep
this recipe true):

- `atlas run <dll> --parallel 2` passes both classes, each running its own build.
- `--parallel 1` passes both too (one worker, still one process per class), so a one-core runner
  works.
- `atlas run <dll>` without `--parallel` runs every class in one process: the first class passes
  and the second fails with the refusal error above.
- `atlas fixture <dll> --scenario <name> --out <file>`, the builder step of a version-compat
  suite (see [[CI Recipes]]), runs its one scenario in its own process, so one project can write
  the world of each build.

The limits:

- It needs the CLI. A plain `dotnet test` runs every class of an assembly in one process, so it
  still collides, and xUnit v2 does not fix the class order, so which class loses varies from run
  to run. Since 0.16.0 the loser fails with the refusal error instead of a missing mod.
- A class that boots more than one host (`FreshWorld`, a degraded `RollbackWorld`,
  `RestartWorld`) stays on its own build: booting the same build again at another path loads
  fine, since only a different build of the identity is refused.
- Never a `ProjectReference` to either build with `ReferenceOutputAssembly` on; see above.

### The staged-mod line

The check also says what it did, one line per staged mod on stderr at each boot:
`[Atlas] staged mod '<id>' for <ScenarioClass>: verified (MVID ..., loaded from '<path>')` when
it compared the staged dll with the assembly the engine bound, or `skipped, ...` with the reason:
not a code mod, a source mod the engine compiles itself, or no staged dll named like the bound
assembly. Source-only and content-only mods have no dll to compare, so for them the check does
nothing, and the line says so.

Since 0.16.0 the line names the scenario class whose boot it is, the same fully qualified name
the isolation summary line uses, and a verified line gives the path of the assembly the engine
bound. With the default layout that is the copy a `ProjectReference` put next to the test
assembly, not the staged copy of it, which is what tells a run that bound the build you meant
from one that did not. So `verified` means the staged dll and the bound assembly are the same
build (the same MVID), not that the staged file is the one the runtime loaded. A host that no class owns, such as one booted by a test of Atlas itself,
prints the line without the class.

The runtime binds an assembly identity once per process, so for every boot after the first in a
process the path names the copy an earlier boot staged, in that boot's scratch folder, which may
be deleted by then. Since 0.16.1 the line says so, ending
`verified (MVID ..., loaded from '<path>', bound by an earlier boot of this process, so that path may be gone)`.
The prefix and the word `verified` are the same as before, so a script that reads the line still
matches. A copy next to the test assembly, the usual layout, and a copy in the boot's own scratch
folder get no note. A folder or zip mod's libraries add a `dependency '<name>' verified` line each
(`skipped` only for the fallback described above), with the same note when it applies.

The line names each mod by the modid in its `modinfo.json`, not by its file or folder name. Under
`dotnet test` it shows in two places only, neither of them the default console: with
`--logger "console;verbosity=detailed"`, and in the TRX, as run-level output (`ResultSummary/Output/StdOut`,
attached to no test; `--logger "trx;LogFileName=run.trx"` writes the file). A plain
`dotnet test` prints no such line. `atlas run` writes it to stderr, so it is on the terminal and
absent from a redirected stdout.
