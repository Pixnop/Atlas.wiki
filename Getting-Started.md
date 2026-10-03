# Getting Started

## Requirements

- A Vintage Story 1.21+ install (server or client, either works: Atlas only needs
  `VintagestoryAPI.dll` and the game's own libraries). 1.21.0 is the floor since Atlas 0.9.0
  (1.21.7 and the latest stable 1.22.7 are CI-verified on every push, the rest of the 1.22
  line on the weekly sweep, 1.20.x works best effort); 1.19.x and older are rejected at boot.
  See [[Compatibility]] for the full per-version sweep results.
- The `VINTAGE_STORY` environment variable set to the Vintage Story install directory (the
  one holding `VintagestoryLib.dll` next to `VintagestoryAPI.dll`, which is what Atlas
  checks for).
- .NET 10 SDK.

## 1. Create the test project

Atlas goes in its own test project, next to your mod, never added to the mod's own project
file: on a `net10.0` mod, the mod project has no test SDK or runner, so `dotnet test` finds
nothing to run there (silently on 0.14.1, which also compiles `Assert`; 0.14.0 and earlier
fail to compile with `CS0103` on any `Assert` call instead). On a `net8.0` mod (Vintage Story 1.21),
0.14.1 fails restore with `NU1202` instead, and 0.14.0 fails with `CS0246` on `Atlas`
instead; see [[Troubleshooting]]. Atlas runs on xUnit v2, 2.9.3 or newer. Start from the stock
template, not xUnit v3 (the `xunit3` template, the `xunit.v3.*` packages): v3 is not
supported, see [[Troubleshooting]]. A test project scaffolded by an older SDK template can
still pin `xunit` below 2.9.3, which fails restore with `NU1107` once Atlas is added; update
it if so, see [[Troubleshooting]].

```sh
dotnet new xunit -n MyMod.Tests
cd MyMod.Tests
dotnet add package Pixnop.Atlas.XUnit
```

This targets `net10.0`, the template's default on the .NET 10 SDK. Keep it there even
though your mod targets `net8.0` for Vintage Story 1.21: Atlas's dependencies, and from
0.14.1 its packaging, are `net10.0`-only, so another framework either fails restore cleanly
(0.14.1 and later, `NU1202`) or installs with the Atlas types missing (0.14.0 and earlier,
`CS0246`). See [[Troubleshooting]].

Always pass `-n`: without it, `dotnet new` names the project after the current folder, so
running it inside a folder called `Xunit` names the project `Xunit` just as surely as typing
it would. Name the project anything except the id of a package it depends on (not
`Pixnop.Atlas.XUnit`, not `Pixnop.Atlas`, not `xunit`, not `Xunit`). A project's identity to
NuGet is its name, so a project named after one of its own dependencies makes restore see a
cycle: it fails with `NU1108: Cycle detected`, for example `Xunit -> xunit (>= 2.9.3)`.
`dotnet add package` can also print that a ProjectReference with the same name already
exists, alongside this error, not instead of it, when the project is named after the
package being added. See [[Troubleshooting]].

Add the `VintagestoryAPI` reference by hand (`dotnet add package` cannot add a raw
`<Reference>`); game types like `BlockPos` appear directly in `IWorldSession` method
signatures used in scenario bodies, so the test project must compile against them:

```xml
<ItemGroup>
  <Reference Include="VintagestoryAPI">
    <HintPath>$(VINTAGE_STORY)\VintagestoryAPI.dll</HintPath>
  </Reference>
</ItemGroup>
```

From `Pixnop.Atlas.XUnit` 0.14.1, the package brings `xunit.assert` itself, so `Assert` is
available with no extra package. On 0.14.0 and earlier, add the `xunit` package too, or
`Assert` fails to compile with `CS0103`. See [[Troubleshooting]].

`Pixnop.Atlas.XUnit` also ships `build/Atlas.E2E.targets` as a `buildTransitive` MSBuild target
(packed into the NuGet package itself, under `buildTransitive/net10.0/Pixnop.Atlas.XUnit.targets`).
For package consumers, this means **no manual `<Import>` is needed**: the target runs
automatically on every build and copies the game's own `Newtonsoft.Json.dll` over whatever
version the test SDK pulled in transitively. Skipping this fix does not fail the build; it
fails at test run time instead, with a confusing `MissingMethodException`. See
[[Troubleshooting]].

<details>
<summary>Building from source instead</summary>

The manual `<Import>` path applies only to consumers building Atlas from source, where the
`buildTransitive` packaging step never runs. Replace the `Pixnop.Atlas.XUnit`
`PackageReference` added above with a `ProjectReference` to `Atlas.XUnit.csproj`, and add
the `Import` by hand:

```xml
<ItemGroup>
  <ProjectReference Include="path/to/Atlas.XUnit/Atlas.XUnit.csproj" />
</ItemGroup>

<!-- Only needed when building from source. Package consumers get this automatically. -->
<Import Project="path/to/build/Atlas.E2E.targets" />
```

See [CONTRIBUTING.md#testing-against-a-source-build](https://github.com/Pixnop/Atlas/blob/main/CONTRIBUTING.md#testing-against-a-source-build)
in the main repository for the up to date steps.

</details>

## 2. Declare assembly-level settings

One declaration is required, one is optional:

```csharp
using Atlas.XUnit;
using Xunit;

// Required in every Atlas test assembly.
[assembly: CollectionBehavior(DisableTestParallelization = true)]

// Optional until you have a mod to stage; a path that does not resolve fails the boot.
// Resolved relative to the test assembly's OUTPUT directory, not the source tree: see
// https://github.com/Pixnop/Atlas/wiki/Mod-Staging.
// [assembly: AtlasMods("relative/path/to/your/mod")]
```

- `CollectionBehavior(DisableTestParallelization = true)` is required: Atlas hosts at most one
  live server per process, so scenario classes cannot run concurrently. Without it, the second
  class to ask for a host fails with an `AtlasSetupException` naming this declaration.
- `AtlasMods` is optional: leave it out and scenarios run against vanilla, which is enough for
  the example below. Its paths (folder, `.zip`, or `.dll`) are resolved relative to the test
  assembly's own output directory, not the source tree, and any path that does not resolve
  fails the boot with an `AtlasSetupException` naming it. See [[Mod Staging]] for the full path
  resolution rules and the MSBuild `ProjectReference` sugar that avoids hand-writing this path.
- If your mod is a project in the same solution, the test project references the mod project,
  never the reverse: a `ProjectReference` back from the mod to the tests fails restore with
  `MSB4006`, a circular dependency in the target graph. See [[Mod Staging]].

## 3. Write a scenario

This one uses a vanilla block, so no mod is required to try Atlas out:

```csharp
using Atlas.Api;
using Atlas.XUnit;
using System.Threading.Tasks;
using Vintagestory.API.MathTools;
using Xunit;

public class MarkerScenarios : AtlasScenarioBase
{
    [AtlasScenario]
    public async Task Chest_Should_BePlaceable_When_WorldIsReady()
    {
        BlockPos pos = World.Spawn.Offset(1, 1, 0);
        World.SetBlock("game:chest-east", pos);
        await World.Ticks(5);
        Assert.Equal("game:chest-east", World.BlockAt(pos).Code.ToString());
    }
}
```

## 4. Run it

```sh
dotnet test
```

Atlas boots a fresh headless server per test class (superflat world, creative playstyle,
fixed seed by default), pumps it on a dedicated game thread, runs your scenario on that
thread, then tears it down.

Set `VSTEST_TESTHOST_SHUTDOWN_TIMEOUT` to `30000` (milliseconds) in the environment of
`dotnet test`, in your shell profile or the CI job, so that a green run leaves nothing behind in
the temp folder:

```sh
VSTEST_TESTHOST_SHUTDOWN_TIMEOUT=30000 dotnet test
```

Without it, vstest kills the test host 100 ms after the last test, releasing the last class's
server takes about 0.9 s, and that class's scratch directory (a megabyte or more, under
`<temp>/atlas`, so `/tmp/atlas` on Linux) stays behind: one per test project per run, and they
add up. With it, vstest waits for the host to exit. That costs about 0.5 to 0.9 s per test
project, once, at the end of the run. It has to be an environment variable, since vstest reads it
in its own process: a `.runsettings` `EnvironmentVariables` entry only reaches the test host and
does not work. `atlas run` does not need it. The measurements are in [[Troubleshooting]].

See [[Writing Scenarios]] for the full attribute reference and authoring rules, [[CLI]] to
run the compiled assembly without VSTest (including multi-process parallel execution), and
[[Troubleshooting]] if something does not work as expected.

The repository's [samples/](https://github.com/Pixnop/Atlas/tree/main/samples) directory
holds a worked example of everything above, with the mods it stages, runnable from a clone
with `VINTAGE_STORY=/path/to/install dotnet test samples/Sample.Scenarios`. It only builds
inside the repository, though: its target framework comes from the repo's
`Directory.Build.props`, and it references Atlas's own source projects rather than the
NuGet package, so a `Sample.Scenarios` folder copied out on its own fails with
`NETSDK1013`. To reuse its scenarios, copy the `.cs` files into a project made as in step 1
above, not the sample's `.csproj`. See [[Troubleshooting]].
