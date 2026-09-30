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

Never list a dependency dll (a shared library your mod references but that carries no
`ModSystem` of its own) as its own entry in `AtlasMods`. `ModStager.Stage` copies only the
path you gave it, not whatever sits next to it in the build output, so a lone dependency dll
lands in the staging root on its own and the game's mod loader rejects it: `<path> declared
as code mod, but there are no .dll files that contain at least one ModSystem or has a ModInfo
attribute`, fatal under `[AtlasWorld(StrictBootDiagnostics = true)]`.

Stage the mod and its dependency together as a folder mod instead: a folder holding
`modinfo.json`, the mod's own `.dll` and the dependency `.dll` side by side, with that folder
listed once in `AtlasMods`. The loader accepts a dll with no `ModSystem` of its own as long as
it sits in a code mod folder alongside one that has one.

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
`AtlasMod` metadata is `true`, and writes the resolved output path of each into
`atlas-mods.generated.txt`, one absolute path per line, directly in `$(TargetDir)` next to the
test assembly.

### Ordering: attribute paths, then manifest paths

`AttributeMapper.Map` reads `atlas-mods.generated.txt` when present and appends its paths
*after* any paths declared via `[assembly: AtlasMods(...)]` or `[AtlasWorld(Mods = ...)]`.
Both sources are staged the same way; the ordering only matters if your mod loader cares
about dependency-sort input order, which in practice it does not since the game's own
dependency resolution reorders mods regardless.

### Stale-file semantics

The manifest is written with `WriteLinesToFile(Overwrite=true)`, so re-builds do not append
stale entries. If no `ProjectReference` carries `AtlasMod=true` in the current build (for
example, after removing the metadata), any leftover manifest from a previous build is deleted
rather than left behind with outdated content. This always-run write/delete pair is
deliberate: with no `Inputs`/`Outputs` declared on the target, there is no up-to-date skip, so
the stale-manifest cleanup is reliable on incremental builds. The cost is a cheap no-op (one
item transform, one `Exists` check) when no reference is tagged, which is the common case for
most consumers of the package.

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
boot fails with a clear error instead of running silently against the wrong build. The
project split above is still what keeps a suite from tripping it.

The check also says what it did, one line per staged mod on stderr at each boot:
`[Atlas] staged mod '<id>': verified (MVID ...)` when it compared the staged dll with the
assembly the engine bound, or `skipped, ...` with the reason: not a code mod, a source mod the
engine compiles itself, or no staged dll named like the bound assembly. Source-only and
content-only mods have no dll to compare, so for them the check does nothing, and the line says
so.

The line names each mod by the modid in its `modinfo.json`, not by its file or folder name, and
a plain `dotnet test` run does not show stderr: pass `--logger "console;verbosity=detailed"` or
read the TRX output to see it.
