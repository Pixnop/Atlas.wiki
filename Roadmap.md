# Roadmap

What is open on the [issue tracker](https://github.com/Pixnop/Atlas/issues), and where each
one stands.

| Issue | Title | Where it stands |
|---|---|---|
| [#100](https://github.com/Pixnop/Atlas/issues/100) | Client-side testing: capture what the server sends to a test player, and a headless-client feasibility spike | Tier 2 shipped in 0.12.0: `ITestPlayer.Client` (highlights, particles, mod-channel packets, chat) and `ITestPlayer.Say`. Tier 1, a real client joined to the embedded server, is explored and parked: the spike ran one live, but there is no supported way to start the client without a cached session key. See [[Client-Side Testing]]. |
| [#67](https://github.com/Pixnop/Atlas/issues/67) | docs+design: scenario order within a class is not source order (bit the wiki's RestartWorld example) | The docs half is done: [[Writing Scenarios]] carries the no-ordering callout, an order-safe `RestartWorld` example and order-safe `RollbackWorld` advice. The design half is open: whether Atlas should offer first-class ordering (an opt-in orderer, or a per-scenario order number) at all, given that ordering encourages coupled scenarios. |

## Delivered

The [changelog](https://github.com/Pixnop/Atlas/blob/main/CHANGELOG.md) is the full record,
release by release. In capability terms, everything below is shipped and documented:

- **Scenario authoring**: `[AtlasScenario]`, parameterized `[AtlasTheory]`, the query and
  action surface on `IWorldSession`, entity stats, command results, dimension-aware queries,
  `PlaceSchematic`, the `Api` escape hatch.
- **World isolation**: the trilogy `FreshWorld` / `RollbackWorld` / `RestartWorld`, with
  rollback covering joined players and mini-dimensions and the `atlas:rollback:*` hooks for
  mods that keep state of their own.
- **World setup**: prebuilt world fixtures authored with `atlas fixture`, pre-boot data file
  seeding (`[AtlasDataFiles]`), folder/zip/dll mod staging and the `AtlasMod` MSBuild sugar.
- **Test players**: headless players in the Playing client state, several per world, kicks and
  `IsConnected`, and what the server sends them (`ITestPlayer.Client`, `Say`).
- **Running scenarios**: `dotnet test`, the `atlas` CLI (`run`, `--filter`, `--list`), the
  machine-readable worker mode, multi-process `atlas run --parallel`, differential TRX
  comparison with `atlas diff`, and `atlas stage` for one-shot `--no-build` runs.
- **Compatibility**: 1.21.0 floor through the `EngineCompat` shim (1.20.x best effort), the
  per-push version matrix, engine-assembly auto-staging so one build runs on several installs,
  and the weekly sweep.

Feature work is demand-driven from here: if Atlas cannot express a scenario your mod needs,
[open an issue](https://github.com/Pixnop/Atlas/issues).
