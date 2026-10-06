# Atlas

Atlas boots a real, headless Vintage Story server inside your `dotnet test` process and lets
you write scenarios in plain C# with xUnit v2. A scenario queries and mutates the live world,
advances it tick by tick, and asserts on it: integration and regression tests against a real
engine, not unit tests against a stand-in. Nothing renders and no client process runs; what the
server sends a test player is still assertable (see [[Client-Side Testing]]).

Atlas is generic: any Vintage Story mod is testable, with no dependency on any particular one.

## A scenario

This one needs no mod, just a vanilla block:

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

Run it with `dotnet test`, after the setup in [[Getting Started]]. No client, no window, no
manual server setup.

## Where to start

[[Getting Started]] for requirements and the first scenario, [[Writing Scenarios]] for the
full attribute and API reference, [[Troubleshooting]] for when something does not work.

## Guides

- **World and players**: [[Writing Scenarios]], the attribute reference, the world-isolation
  trilogy (fresh, rollback, restart), fixtures, dimensions, test players.
- **Boot checks and server cost**: [[Boot Diagnostics]] asserts a mod booted clean;
  [[Measuring Server Cost]] profiles a scenario's server-side cost with `MeasureTicks`.
- **Client-side assertions**: [[Client-Side Testing]], what the server sent a test player
  (highlights, particles, packets, chat, entity arrivals, player data, player groups), with no
  client process.
- **Staging mods**: [[Mod Staging]], folder/zip/dll staging, `AtlasMods` and the `AtlasMod`
  MSBuild sugar.
- **CLI and CI**: [[CLI]], the `atlas` tool, filtering, parallel execution, world fixtures and
  differential TRX comparison; [[CI Recipes]], a GitHub Actions recipe and version matrix.
- **Reference**: [[Architecture]], the three layers and the game-thread pump; [[Glossary]],
  one name per concept; [[Compatibility]], supported versions and multi-install runs;
  [[Roadmap]], open issues and what shipped.

## Version and compatibility

Current stable version: **v0.16.1**, a patch on 0.16.0: a class whose first boot fails is not
booted again, the staged-build check covers the libraries at the root of a folder mod, and
timeouts and failures name what to change. 0.16.0 added the entities, player data and player
groups a test player was sent, `KnowsEntity` for what its client still holds, `SaveNow`,
`AtlasMod` for folder mods, and the engine's logged errors in a failing scenario's output. See the
[release notes](https://github.com/Pixnop/Atlas/releases) and the
[CHANGELOG](https://github.com/Pixnop/Atlas/blob/main/CHANGELOG.md) for the full list.

Supported: Vintage Story 1.21.0 through 1.22.7, 1.20.x best effort; 1.19.x and older are
rejected at boot. See [[Compatibility]] for the per-version sweep.

## Links

- [NuGet package](https://www.nuget.org/packages/Pixnop.Atlas.XUnit)
- [Mod DB page](https://mods.vintagestory.at/atlas): follow releases and leave feedback.
- [GitHub repo](https://github.com/Pixnop/Atlas)
- [Issues](https://github.com/Pixnop/Atlas/issues): bug reports and feature requests.
