# CI Recipes

Atlas needs a real Vintage Story server install to run its E2E suite: the game files are not
redistributable, so every CI job downloads them from the official CDN and points
`VINTAGE_STORY` at the extracted `VintagestoryAPI.dll` folder.

The recipe below is trimmed from Atlas's own `.github/workflows/ci.yml`, adapted for a
consumer project (a mod's own test suite) rather than Atlas itself.

## Full recipe

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: "true"
  VS_VERSION: "1.22.7"

jobs:
  build-and-pure-tests:
    name: Build & pure tests
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET 10
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - name: Cache Vintage Story server
        id: cache-vs
        uses: actions/cache@v4
        with:
          path: ~/vs
          key: vs-server-linux-x64-${{ env.VS_VERSION }}

      - name: Download Vintage Story server
        if: steps.cache-vs.outputs.cache-hit != 'true'
        run: |
          set -e
          curl -sSL --proto '=https' --proto-redir '=https' -o vs_server.tar.gz \
            "https://cdn.vintagestory.at/gamefiles/stable/vs_server_linux-x64_${VS_VERSION}.tar.gz"
          mkdir -p "$HOME/vs"
          tar -xzf vs_server.tar.gz -C "$HOME/vs"

      - name: Export VINTAGE_STORY
        run: |
          set -e
          DLL_DIR="$(dirname "$(find "$HOME/vs" -name VintagestoryAPI.dll | head -1)")"
          echo "VINTAGE_STORY=$DLL_DIR" >> "$GITHUB_ENV"

      - name: Build
        run: dotnet build YourSolution.sln -c Release

      # Tests that do not need a live embedded server: fast feedback, no VS download needed
      # if you split this into its own job without the VS setup steps.
      - name: Pure tests
        run: |
          dotnet test tests/YourMod.Pure.Tests \
            -c Release \
            --filter "Category!=E2E" \
            --logger "trx;LogFileName=pure-tests.trx" \
            --results-directory TestResults

      - name: Upload pure test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: pure-tests-trx
          path: TestResults/pure-tests.trx

  e2e:
    name: E2E scenarios (VS ${{ matrix.vs-version }})
    runs-on: ubuntu-latest
    timeout-minutes: 30
    needs: build-and-pure-tests
    strategy:
      fail-fast: false
      matrix:
        # Floor plus latest: the cheap matrix that still catches both ends of the range.
        vs-version: ["1.21.7", "1.22.7"]

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET 10
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - name: Cache Vintage Story server
        id: cache-vs
        uses: actions/cache@v4
        with:
          path: ~/vs
          key: vs-server-linux-x64-${{ matrix.vs-version }}

      - name: Download Vintage Story server
        if: steps.cache-vs.outputs.cache-hit != 'true'
        run: |
          set -e
          curl -sSL --proto '=https' --proto-redir '=https' -o vs_server.tar.gz \
            "https://cdn.vintagestory.at/gamefiles/stable/vs_server_linux-x64_${{ matrix.vs-version }}.tar.gz"
          mkdir -p "$HOME/vs"
          tar -xzf vs_server.tar.gz -C "$HOME/vs"

      - name: Export VINTAGE_STORY
        run: |
          set -e
          DLL_DIR="$(dirname "$(find "$HOME/vs" -name VintagestoryAPI.dll | head -1)")"
          echo "VINTAGE_STORY=$DLL_DIR" >> "$GITHUB_ENV"

      - name: E2E tests
        env:
          # Let the test host release the last class's server before vstest kills it
          # (100 ms by default); see Troubleshooting.
          VSTEST_TESTHOST_SHUTDOWN_TIMEOUT: "30000"
        run: |
          dotnet test tests/YourMod.E2E.Tests \
            -c Release \
            --filter "Category=E2E" \
            --logger "trx;LogFileName=e2e-tests.trx" \
            --results-directory TestResults

      - name: Upload E2E test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: e2e-tests-trx-${{ matrix.vs-version }}
          path: TestResults/*.trx

      # A red class keeps its scratch directory for the server-main.log inside it; on a
      # runner that evidence dies with the job unless it is uploaded.
      - name: Upload kept scratch server logs
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: e2e-scratch-logs-${{ matrix.vs-version }}
          path: /tmp/atlas/*/Logs/server-main.log
          if-no-files-found: ignore
```

## Notes

- **Installing the CLI**: the snippets below that call `atlas` need the tool on the runner
  first, so add a `run: dotnet tool install -g Pixnop.Atlas.Cli` step before the test step.
  See [[CLI]].
- **Pure vs E2E filters**: split your test suite into a fast "pure" category (no live server,
  runs on every push) and an "E2E" category (`--filter "Category=E2E"`, needs `VINTAGE_STORY`
  and a real embedded server boot). This mirrors Atlas's own split between
  `Atlas.Pure.Tests` and `Atlas.Engine.Tests`.
- **Version matrix pattern**: floor plus latest is the cheap matrix that still catches both
  ends of the supported range, with `fail-fast: false` so one leg failing does not hide the
  others. Atlas's own `ci.yml` runs the same two versions per push, splitting each into three
  whole-class shards to keep the pull request verdict near nine minutes, and leaves the wider
  spread to a full compatibility sweep across major/minor versions on a schedule (see
  [[Compatibility]]). A mod's suite rarely needs more than its own floor and the current
  stable.
- **Scratch logs as artifacts**: a failing scenario class keeps its scratch directory, whose
  `server-main.log` is where the engine wrote the stop reason and the failing stack. Uploading
  it on failure is what makes a red CI run diagnosable without a local repro. See
  [[Troubleshooting]] for the retention rules and `ATLAS_KEEP_SCRATCH`.
- **Shutdown timeout**: `VSTEST_TESTHOST_SHUTDOWN_TIMEOUT=30000` on the `dotnet test` step
  gives the test host time to release the last class's server before vstest kills it, which
  otherwise leaves that class's scratch directory behind after a green run. It matters on a
  self-hosted runner that keeps its temp path between jobs; a hosted runner is discarded anyway.
  It costs 0.6 to 0.8 s at the end of each test project's run (against 0.1 s without it), once per
  project and not per class. See [[Troubleshooting]].
- **TRX output**: `--logger "trx;LogFileName=..."` plus `--results-directory` gives every job a
  standard `dotnet test` TRX file, uploaded as a build artifact for later inspection; nothing
  custom is needed for reporting.
- **Parallel execution**: the E2E step can swap `dotnet test` for the atlas CLI's
  multi-process orchestrator:

  ```sh
  dotnet build tests/YourMod.E2E.Tests -c Release
  atlas run tests/YourMod.E2E.Tests/bin/Release/net10.0/YourMod.E2E.Tests.dll \
    --parallel --trx TestResults/e2e-tests.trx
  ```

  One worker subprocess per scenario class, and `--trx` writes one aggregated VSTest-style
  TRX report, so the artifact upload step above keeps working unchanged. Mind the tradeoff
  on small runners: each worker boots its own embedded server and wants roughly two cores,
  which is why the default worker count is half the cores. On a 2-core hosted runner that
  default is 1 worker, so `--parallel` buys nothing over `dotnet test` there; it pays off on
  larger self-hosted or paid runners with several scenario classes. See [[CLI]].
- **Multi-install lane**: to run one build against several installs without a rebuild per
  install, build once, then pre-stage and run per install:

  ```sh
  VINTAGE_STORY="$VS_LATEST_DIR" dotnet build tests/YourMod.E2E.Tests -c Release
  for dir in "$VS_LATEST_DIR" "$VS_FLOOR_DIR"; do
    VINTAGE_STORY="$dir" atlas stage tests/YourMod.E2E.Tests/bin/Release/net10.0
    VINTAGE_STORY="$dir" dotnet test tests/YourMod.E2E.Tests -c Release --no-build \
      --filter "Category=E2E"
  done
  ```

  `atlas stage` runs the engine-assembly staging decision in its own process, so the test run
  finds nothing left to do and never pays the fail-then-rerun cycle. Build against the newest
  install you target: staging can put an older install's engine assemblies into an output built
  against a newer one, but not the reverse, which is why Atlas's own `ci.yml` builds this lane
  against the highest version in it. Scenario bodies must stay
  inside the API surface every targeted version shares; see [[Compatibility]] and the
  cross-version rules in [[Writing Scenarios]].
- **The shutdown flake**: Vintage Story (confirmed on 1.22.2 and 1.22.3) occasionally throws a
  `NullReferenceException` from `ServerSystemMonitor.Dispose()` during embedded server
  teardown. Atlas catches and swallows this specific failure; it does not fail your test run
  and is not something CI needs to work around. It is an engine bug, tracked upstream as
  [VintageStory-Issues#9798](https://github.com/anegostudios/VintageStory-Issues/issues/9798).
  See [[Troubleshooting]].
- **Version-compat suites**: testing two builds of the same mod against each other (a fixture
  world saved by one build, loaded by the other) needs one test project per staged build,
  never a `ProjectReference` to one build while staging another in the same process (see
  [[Mod Staging]] for why), or one project run with `atlas run --parallel`, which gives each
  class a process of its own (the recipe is on that page, and a plain `dotnet test` still
  collides). Build each fixture with `atlas fixture` as its own step, ahead of the verifier that
  boots it:

  ```sh
  dotnet tool install -g Pixnop.Atlas.Cli
  export VINTAGE_STORY="$VS_LATEST_DIR"
  dotnet build tests/YourMod.Compat.Release -c Release   # stages the published release
  dotnet build tests/YourMod.Compat.Dev -c Release       # stages the dev build
  atlas fixture tests/YourMod.Compat.Release/bin/Release/net10.0/YourMod.Compat.Release.dll \
    --scenario BuildsReleaseWorld --out fixtures/release.vcdbs
  atlas fixture tests/YourMod.Compat.Dev/bin/Release/net10.0/YourMod.Compat.Dev.dll \
    --scenario BuildsDevWorld --out fixtures/dev.vcdbs
  dotnet test tests/YourMod.Compat.Dev -c Release --no-build       # boots fixtures/release.vcdbs
  dotnet test tests/YourMod.Compat.Release -c Release --no-build   # boots fixtures/dev.vcdbs
  ```

  `atlas fixture` exits 1 when its builder fails and writes nothing, so a failed step stops the
  job before any verifier runs; add `--force` if the `--out` path can already exist (a
  cached or reused workspace). A verifier's `SaveFile` is relative to its own test assembly's
  directory, so it points back at the `fixtures` folder with `../` segments, the way
  `AtlasMods` paths do. See [[CLI]] for the flags and exit codes.
- **Performance baselines** (since 0.14.0): `World.MeasureTicks(count)` can
  back a CI performance gate the way a benchmark-baseline JSON plus a CI job does in other
  harnesses. Keep a small baselines file (expected p95 busy time per pass, plus a tolerance),
  have a scenario call `MeasureTicks` over a representative window and write its
  `BusyTime.P95Ms` out, then fail the job only when the measured p95 exceeds
  `expectedP95Ms + toleranceMs`. Keep the tolerance: a shared runner is noisier than a quiet
  dev machine, and a gate without one fails on scheduling noise as often as on a real
  regression. Full recipe, JSON shape and script: [[Measuring Server Cost]].
- **Job timeouts**: set an explicit `timeout-minutes` on every job that boots a real server.
  A stuck embedded server boot (bad `VINTAGE_STORY`, corrupted download) should fail the job
  in minutes, not consume the whole Actions timeout budget.
- **Caching**: the Vintage Story server archive rarely changes for a pinned version, so
  `actions/cache` keyed on the version string avoids re-downloading it on every run.
