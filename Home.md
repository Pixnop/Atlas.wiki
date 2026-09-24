# Atlas

Atlas boots a real, headless Vintage Story server inside your `dotnet test` process and lets
you write scenarios in plain C# with xUnit v2. A scenario queries and mutates the live world,
advances it tick by tick, and asserts on it: integration and regression tests against a real
engine, not unit tests against a stand-in. Client-side assertions are part of it too: what the
server sends a test player (block highlights, particles, mod-channel packets, chat) is
captured and decoded as a real client would decode it. Nothing renders and no client process
runs, so a mod's own client code (renderers, dialogs, hotkeys) stays out of reach.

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

Run it with `dotnet test`. No client, no window, no manual server setup.

## Where to start

[[Getting Started]] for requirements and the first scenario, [[Writing Scenarios]] for the
full attribute and API reference, [[Troubleshooting]] for when something does not work.

## Guides

- **World and players**: [[Writing Scenarios]], the attribute reference, the world-isolation
  trilogy (fresh, rollback, restart), fixtures, dimensions, test players.
- **Boot checks and server cost**: [[Boot Diagnostics]] asserts a mod booted clean;
  [[Measuring Server Cost]] profiles a scenario's server-side cost with `MeasureTicks`.
- **Client-side assertions**: [[Client-Side Testing]], what the server sent a test player
  (highlights, particles, packets, chat), with no client process.
- **Staging mods**: [[Mod Staging]], folder/zip/dll staging, `AtlasMods` and the `AtlasMod`
  MSBuild sugar.
- **CLI and CI**: [[CLI]], the `atlas` tool, filtering, parallel execution, world fixtures and
  differential TRX comparison; [[CI Recipes]], a GitHub Actions recipe and version matrix.
- **Reference**: [[Architecture]], the three layers and the game-thread pump; [[Glossary]],
  one name per concept; [[Compatibility]], supported versions and multi-install runs;
  [[Roadmap]], open issues and what shipped.

## Version and compatibility

Current version: **v0.14.1**. See the [release notes](https://github.com/Pixnop/Atlas/releases)
and the [CHANGELOG](https://github.com/Pixnop/Atlas/blob/main/CHANGELOG.md) for what changed.

Supported floor is Vintage Story 1.21.0 through 1.22.7, with 1.20.x best effort; 1.19.x and
older are rejected at boot. See [[Compatibility]] for the per-version sweep.

## Links

- [NuGet package](https://www.nuget.org/packages/Pixnop.Atlas.XUnit)
- [Mod DB page](https://mods.vintagestory.at/atlas)
- [GitHub repo](https://github.com/Pixnop/Atlas)
- [Issues](https://github.com/Pixnop/Atlas/issues)
