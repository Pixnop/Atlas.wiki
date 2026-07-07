# Atlas

Atlas is an in-process integration-test harness for Vintage Story mods. It boots a real,
headless Vintage Story server inside your `dotnet test` process, drives it tick by tick, and
lets you write deterministic scenarios in plain C# with xUnit.

Atlas is generic: any Vintage Story mod is testable, with no dependency on any particular mod.

**Current version: v0.6.0**, published on
[NuGet](https://www.nuget.org/packages/Pixnop.Atlas.XUnit). Recent releases added world
rollback (`[AtlasScenario(RollbackWorld = true)]`, a clean world roughly 25x faster than a
host recycle), multi-process parallel execution (`atlas run --parallel`), a machine-readable
CLI worker mode (`--worker`, JSONL events), the `atlas` CLI itself, pre-boot data file
seeding (`[AtlasDataFiles]`), and prebuilt world saves (`[AtlasWorld(SaveFile = ...)]`). See
the [changelog](https://github.com/Pixnop/Atlas/blob/main/CHANGELOG.md) for the full
history.

## 15-line example

```csharp
using Atlas.Api;
using Atlas.XUnit;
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
| [[Writing Scenarios]] | Attribute reference, time model, world isolation (rollback, fresh worlds) and fixtures, data file seeding, dimensions, test players, command results, the `Api` escape hatch |
| [[Mod Staging]] | Folder/zip/dll staging, `AtlasMods`, the MSBuild `AtlasMod` sugar |
| [[CLI]] | The `atlas run` reference, filtering and listing, worker mode and the JSONL protocol, multi-process `--parallel` execution |
| [[Architecture]] | The three layers, the game-thread pump, the bridge rendezvous |
| [[CI Recipes]] | GitHub Actions recipe, version matrix, TRX output, parallel execution |
| [[Compatibility]] | Supported Vintage Story versions, the weekly sweep |
| [[Troubleshooting]] | Common exceptions and how to resolve them |
| [[Roadmap]] | Open issues and what's next |

## Community

- [Mod DB page](https://mods.vintagestory.at/atlas): follow releases and leave feedback.
- [NuGet package](https://www.nuget.org/packages/Pixnop.Atlas.XUnit).
- [Issue tracker](https://github.com/Pixnop/Atlas/issues): bug reports and feature requests.
