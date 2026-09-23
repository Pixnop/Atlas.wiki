# Atlas

Atlas is an in-process integration-test harness for Vintage Story mods. It boots a real,
headless Vintage Story server inside your `dotnet test` process, drives it tick by tick, and
lets you write deterministic scenarios in plain C# with xUnit.

Atlas is generic: any Vintage Story mod is testable, with no dependency on any particular mod.

**Current version: v0.14.1**, published on
[NuGet](https://www.nuget.org/packages/Pixnop.Atlas.XUnit). `Pixnop.Atlas.XUnit` now brings
`xunit.assert` itself, so `Assert` is available with Atlas alone, a net10.0 project that also
pulls xUnit v3 fails the build with a clear Atlas error (`ATLAS001`) instead of an ambiguous
`CS0433`, and a test project not on net10.0 now fails restore with NU1202 instead of
installing without Atlas's own packages; see [[Getting Started]] and [[Troubleshooting]]. The
0.14.0 release added the rest of this paragraph: `World.BootDiagnostics` lists every
engine warning, error or fatal logged since the boot started, each entry carrying its level,
source and the asset it names when there is one; `[AtlasWorld(StrictBootDiagnostics = true)]`
turns a bad boot into a failing test outright, `[AtlasAllowBootDiagnostic]` lets strict mode
ignore one deliberate entry instead of being all-or-nothing, and `ExcludeAssemblyMods` boots a
class without the assembly-wide mod set, for a vanilla baseline or a narrower set (see
[[Boot Diagnostics]]). `World.MeasureTicks(count)` profiles a window of ticks: busy time, wall
time and allocated bytes, honestly documented as unable to attribute cost to a specific mod,
method or line (see [[Measuring Server Cost]]). Two fixes ship alongside: a class host whose
boot threw is now disposed before the exception reaches the caller instead of leaving the next
class to boot while it is still tearing down, and `JoinPlayer` no longer fails intermittently
with "Collection was modified" in its inventory wait. Validated by two real consumer projects
with no regression: one project's full suite (30 scenarios) on all three release candidates,
with strict boot diagnostics exercised against its own mod, and the other's 20 scenarios on
vanilla and Stratum on rc.1 and rc.2. 0.13.0 adds no API and carries one
breaking change: `atlas fixture` and worker mode need a scenario assembly rebuilt against this
release, because the CLI now calls `Atlas.XUnit` by compiled signature instead of by member
name, and a mismatch exits 2 with one line naming both versions in place of the three different
endings it used to have (`atlas stage` is unaffected, having called `Atlas` this way since
0.11.0). An exception thrown by an `Until` predicate now faults that wait, on the tick it was
thrown, instead of going unhandled into the engine's tick loop and leaving the scenario to hang
until its watchdog fired. The rest is housekeeping a consumer still sees: the XML documentation
shipped in the packages was audited against the code it describes, the assemblies report the
release version instead of the `0.1.0.0` every one of them had claimed since 0.1.0, the packages
carry an icon and a readme written for nuget.org, and `samples/` gained a README plus scenarios
for test players and world isolation. The 0.12 line makes the client side
of a mod assertable with no client process: `ITestPlayer.Client` captures what the server
sends a test player, decoded as a real client would decode it, so a scenario reads
`Highlights(slot)` (block highlight positions and colors, the slot's current state),
`Particles()` (every spawn: position, velocity, quantity, color), `Packets<T>("channel")` (mod
network channel messages, decoded through the server's own registry) and `ChatLines()`, with
color records carrying the raw packed `Color` plus a decoded `Rgba` in the byte order each
effect renders with. `ITestPlayer.Say(message)` speaks through the real client chat packet
path, so command replies land in `ChatLines()`, readable right after the call returns.
Field-validated by the first consumer, a real mod whose thermal overlay is asserted with zero
client (see [[Client-Side Testing]]). Atlas also builds against Vintage Story 1.22.4 through
1.22.7 again, with the floor 1.21.7 and the latest stable 1.22.7 on the per-push CI lane and
1.22.0 to 1.22.6 on the weekly sweep. Earlier releases completed the differential-CI toolkit
(`atlas diff --json-tests` for per-test outcome, duration and stdout in the diff's JSON,
`atlas stage` to pre-stage the engine assembly ahead of a one-shot `--no-build` run), made
differential testing first class (`atlas diff`, exit codes gating CI directly), exposed the
embedded server's real entity-simulation tick count (`IWorldSession.EntitySimulationTicks`),
added engine-assembly auto-staging so a prebuilt test assembly runs against whichever install
`VINTAGE_STORY` points at without a rebuild, lowered the supported floor to 1.21 (1.20.x
best-effort) through the `EngineCompat` shim, added `[AtlasTheory]` (contributed by Seggr),
brought test players to the Playing client state, made world rollback universal (joined
players, mini-dimensions, the `atlas:rollback:*` mod-cooperation hooks), completed the
isolation trilogy (`FreshWorld`/`RollbackWorld`/`RestartWorld`), and added `atlas fixture`
world-fixture authoring, `IWorldSession.PlaceSchematic`, multi-process parallel execution
(`atlas run --parallel`), the machine-readable worker mode (`--worker`, JSONL events), the
`atlas` CLI itself and pre-boot data file seeding (`[AtlasDataFiles]`). See the
[changelog](https://github.com/Pixnop/Atlas/blob/main/CHANGELOG.md) for the full history.

## 15-line example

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

Run it with `dotnet test`. No client, no window, no manual server setup.

## Documentation

| Page | Covers |
|---|---|
| [[Getting Started]] | Requirements, quickstart, first scenario, run |
| [[Writing Scenarios]] | Attribute reference, parameterized scenarios (`[AtlasTheory]`), time model, the world-isolation trilogy (fresh, rollback, restart), world fixtures and schematics, data file seeding, dimensions, test players, command results, the `Api` escape hatch |
| [[Boot Diagnostics]] | Reading `World.BootDiagnostics`, failing a class's boot outright with `StrictBootDiagnostics`, allowing a deliberate entry, booting without the assembly's mods |
| [[Measuring Server Cost]] | Profiling a scenario's server-side cost with `MeasureTicks`, what it can and cannot see, wiring a CI performance-baseline gate |
| [[Client-Side Testing]] | Asserting what the server sends a test player (highlights, particles, mod-channel packets, chat) with no client process, `Say` and its wait guarantee, what a mod must expose, where the headless-client work stands |
| [[Mod Staging]] | Folder/zip/dll staging, `AtlasMods`, the MSBuild `AtlasMod` sugar |
| [[CLI]] | The `atlas run` reference, filtering and listing, worker mode and the JSONL protocol, multi-process `--parallel` execution, authoring world fixtures with `atlas fixture`, differential TRX comparison with `atlas diff`, pre-staging a test output with `atlas stage` |
| [[Architecture]] | The three layers, the game-thread pump, the bridge rendezvous, the patterns in use, the decision records |
| [[Glossary]] | One canonical name per concept, and the synonyms this project avoids |
| [[CI Recipes]] | GitHub Actions recipe, version matrix, TRX output, parallel execution |
| [[Compatibility]] | Supported Vintage Story versions, multi-install auto-staging (build newest, run older), the weekly sweep |
| [[Troubleshooting]] | Common exceptions and how to resolve them |
| [[Roadmap]] | Open issues and what's next |

## Community

- [Mod DB page](https://mods.vintagestory.at/atlas): follow releases and leave feedback.
- [NuGet package](https://www.nuget.org/packages/Pixnop.Atlas.XUnit).
- [Issue tracker](https://github.com/Pixnop/Atlas/issues): bug reports and feature requests.
