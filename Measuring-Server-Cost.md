# Measuring Server Cost

Since 0.14.0, `World.MeasureTicks(count)` runs `count` ticks, the same
wait `Ticks(n)` uses, while watching what the game thread did across them. It answers a
recurring field request: a mod author profiling their own code paths through a live Atlas
host, as a supported, documented feature rather than an unsupported side effect.

```csharp
await World.Ticks(20); // let the boot's tail end settle first, same as any tick-sensitive assertion

TickMeasurement measured = await World.MeasureTicks(100);

Assert.True(measured.BusyTime.MedianMs < 5, $"median pass grew to {measured.BusyTime.MedianMs}ms");
```

`TickMeasurement` reports:

| Member | Meaning |
|---|---|
| `Passes` | Engine passes actually sampled (measured, not assumed equal to the requested count). |
| `BusyTime` | Min/median/p95/max per-pass busy time in milliseconds, excluding the engine's own pacing sleep, the same number the engine's own "Server overloaded" warning is computed from, not a stopwatch wrapped around the pass from outside. Since 0.16.0 it also carries `MeanMs` and `TotalMs`, see below. |
| `WallTime` | The whole wait's wall-clock time, pacing sleep included. |
| `AllocatedBytes` | Game-thread allocations across the window (`GC.GetAllocatedBytesForCurrentThread`), an exact per-thread count, not a process-wide one. |

## The mean and the total

Since 0.16.0, `BusyTime.TotalMs` is the sum of the per-pass busy times in the window, and
`BusyTime.MeanMs` is that sum over `Passes`, as a `double`:

```csharp
TickMeasurement measured = await World.MeasureTicks(200);

Assert.True(measured.BusyTime.MeanMs < 2.5, $"mean pass grew to {measured.BusyTime.MeanMs:F3}ms");
```

What the mean is, exactly: the mean of the per-pass busy times as the engine measures them, and
the engine measures each pass in whole milliseconds. So the mean can be fractional (two 1 ms
passes and one 2 ms pass read 1.333), but it is not a sub-millisecond timing. Every pass is
floored to a whole millisecond before it is counted, which makes the mean never higher than the
true mean and less than one millisecond below it. A server whose passes each really cost 1.4 ms
reads 1.0. `TotalMs` carries the same flooring, up to one millisecond per pass.

It is the engine's own `tickTimeTotal / ticksTotal`, over the passes of your window. The engine
adds each pass's busy time to a running `tickTimeTotal` and counts the pass in `ticksTotal`, and
the samples `MeasureTicks` reads are those same values, so over the same passes `TotalMs` is the
growth of `tickTimeTotal` and `Passes` is the growth of `ticksTotal`. The difference is the
window. Every two seconds the engine moves to a fresh bucket and zeroes both, so reading them directly
gives the mean of whatever fell in the current two-second bucket. `MeanMs` covers exactly the ticks you
asked for. A suite that read those counters by reflection can read `MeanMs` instead.

Like every stat here, the mean sees only what happens inside the server pass on the game thread,
and it moves with the same run-to-run noise as the median and the p95. Use it to trend a cost
across repeated windows, not to read one window as exact.

## What it can and cannot see

It is a profiling tool built from a live running server, not an instrumenting profiler: it
cannot attribute cost to a specific mod, method or line, only to "this window of N ticks", and
it cannot see work the engine does off the game thread (networking, chunk generation, the
background assets build). Busy time is read at whole-millisecond resolution, so a fast, idle
pass commonly reads as 0ms; that is the documented ceiling of the technique, not a bug. Prefer
comparing medians or p95s across repeated windows over trusting one window's numbers alone.

Each joined test player adds a tick listener that only takes its packets out of the connection's
receive buffer (see [[Client-Side Testing]]). It runs inside the server pass, so it is inside the
window and is not excluded. Measured on 1.21.7 and 1.22.3 with three players, the per-pass
listener costs about 1 microsecond and allocates under 0.25 KB per pass, below the millisecond
resolution of `BusyTime`, with no change in its median, its p95 or `AllocatedBytes` beyond noise.
A read on `player.Client` made inside the window (in an `Until` predicate, say) decodes on the game
thread and counts in `AllocatedBytes`, as it always did.

## Allocation per pass

`AllocatedBytes` is one total for the window. When the question is whether a pass allocates at
all (a mod that should not, a regression of a few KB, one pass that spikes), a tick listener
gives a figure per pass, from the same counter:

```csharp
const int Passes = 300;
List<long> perPass = new(Passes + 8);          // sized up front, so the listener allocates nothing itself
long last = GC.GetAllocatedBytesForCurrentThread();
long id = World.Api.Event.RegisterGameTickListener(_ =>
{
    long now = GC.GetAllocatedBytesForCurrentThread();
    perPass.Add(now - last);
    last = now;
}, 1);

await World.Ticks(Passes);
World.Api.Event.UnregisterGameTickListener(id);

long[] bytes = perPass.Skip(1).ToArray();      // the first sample starts at the registration, not at a pass
long median = bytes.OrderBy(b => b).ElementAt(bytes.Length / 2);
Assert.True(median < MyBound, $"the median pass allocated {median} bytes");   // MyBound: measure your scene first
```

The listener runs on the game thread, once per server pass, which is also the thread the scenario
body runs on. That is what makes `GC.GetAllocatedBytesForCurrentThread` the right counter, the
one `MeasureTicks` reads: it counts what the game thread allocated, to the byte, and nothing
that chunk generation or the network threads did. Checked by recording the thread inside such a
listener: every call over a 100 pass window ran on the thread named `atlas-game`, the thread of
the scenario body, on 1.21.7, 1.22.3 and 1.22.7. A sample is the gap between two firings, so it
holds one whole pass with every other listener's work in it, and any scenario code that ran
between the two (none while a `Ticks` waits, but an `Until` predicate runs inside the pass and
counts). The mean of the samples agreed with `AllocatedBytes / Passes` from `MeasureTicks` over a
separate window of the same boot, within 2.5 percent on every boot checked (9.40 KB against
9.42 KB on one boot of 1.22.3).

What a pass allocates is a property of the engine, the boot and the scene, so measure it before
you set a bound. In a flat world with one joined player and no mod, the median pass allocated
7.4 to 8.5 KB over four boots of 1.22.3, 7.3 KB on 1.22.7 and 38.7 to 40.1 KB on 1.21.7. Within
one boot idle passes repeat to the byte (the same value on 119 to 137 of 298 passes), but the
repeated value moved by about 1 KB from one boot to the next. Single passes well above the median
turn up too (41.9 KB against 8.4 KB on 1.22.3, 73.5 KB against 40.1 KB on 1.21.7). Assert on the
median or a percentile with a margin of a few KB, or compare two windows of one boot, and do not
assert on the maximum.

## CI performance baselines

`MeasureTicks` can back a CI performance-baseline gate, the way a benchmark-baseline JSON plus
a CI job does in other harnesses: keep a small `tick-timing-baselines.json` (one entry per
watched scenario, an expected p95 busy-time-per-pass in milliseconds plus a tolerance), have a
scenario call `MeasureTicks` over a representative window and write its `BusyTime.P95Ms` out,
and compare the two with a short script that fails only when the measured p95 exceeds
`expectedP95Ms + toleranceMs`:

```json
{ "version": 1, "baselines": { "MyExpensiveTickHandler": { "expectedP95Ms": 8, "toleranceMs": 4 } } }
```

The scenario writes its measured p95 to a result file keyed the same way:

```csharp
TickMeasurement measured = await World.MeasureTicks(200);
File.WriteAllText(
    "tick-timing-results.json",
    $$"""{"scenario": "MyExpensiveTickHandler", "p95Ms": {{measured.BusyTime.P95Ms}}}""");
```

```python
import json, sys

baselines = json.load(open("tick-timing-baselines.json"))["baselines"]
result = json.load(open("tick-timing-results.json"))
baseline = baselines[result["scenario"]]
limit = baseline["expectedP95Ms"] + baseline["toleranceMs"]

if result["p95Ms"] > limit:
    sys.exit(f"{result['scenario']}: p95 {result['p95Ms']}ms exceeds {limit}ms")
```

Keep the tolerance: wall time and allocations both carry real run-to-run spread even on a
single quiet machine, and a shared CI runner is noisier still. A gate without a tolerance
fails on scheduling noise as often as on a real regression. See
[docs/specs/2026-09-23-tick-timing.md](https://github.com/Pixnop/Atlas/blob/main/docs/specs/2026-09-23-tick-timing.md)
for the full recipe and the measured noise it is based on. See [[CI Recipes]] for wiring this
into a workflow.
