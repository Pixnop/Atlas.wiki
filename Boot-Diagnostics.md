# Boot Diagnostics

Since 0.14.0. Vintage Story's own asset loader already checks a mod's
assets at boot (JSON syntax, property types, recipe ingredients resolving to a real item) and
logs when one is wrong; normally that only reaches `server-main.log`. Atlas records it
instead, so "does my mod boot clean" is something a scenario can assert directly:

```csharp
[AtlasScenario]
public Task Mod_Should_LoadWithNoErrors()
{
    Assert.DoesNotContain(World.BootDiagnostics, e => e.Level is EnumLogType.Error or EnumLogType.Fatal);
    return Task.CompletedTask;
}
```

`World.BootDiagnostics` is a read-only `IReadOnlyList<BootDiagnosticEntry>`: every engine log
entry at `Warning` level or above, oldest first, recorded from the start of the boot (before
the mod-under-test's own assets ever load) for as long as the class host is alive.
Scenario-time warnings show up here too, not only boot-time ones. The engine's own "Server
overloaded. A tick took Nms to complete." warning is never recorded, since it reports machine
load rather than a problem with any mod. Each entry has:

| Member | Meaning |
|---|---|
| `Level` | `EnumLogType.Warning`, `.Error` or `.Fatal`. Nothing below `Warning` is kept. |
| `Source` | The mod that produced the entry, or `"unknown"`. A mod is named only when the entry came through that mod's own `Mod.Logger`, which Atlas subscribes to from the start of the boot; anything else (a mod writing through `api.Logger`, the engine's asset and recipe checks) reads `"unknown"`. The one exception is the engine's own error about a mod container while the mod list is still being built: it is attributed by the name it logs only when that name matches a mod that ended up loaded, so a dll whose `ModInfo` never parses stays `"unknown"`. |
| `SourceHint` | The `"[name] "` prefix the message started with, kept when `Source` is `"unknown"`; `null` when there was no prefix or once `Source` is verified. A clue for a human, not a trust signal. `AtlasBootDiagnosticsException` prints such an entry's source as `unknown, hint <name>`. |
| `Message` | The formatted text (format arguments substituted), with a leading `"[name] "` prefix stripped whenever there was one and no timestamp or level, so it is close to but not exactly the `server-main.log` line. |
| `AssetPath` | The asset the message appears to be about (e.g. `"mymod:blocktypes/broken.json"` or `"mymod:brokenblock"`), when the message names one; `null` otherwise. Best effort: a message naming more than one asset (a recipe naming both its output and its missing ingredient) only gets the first one, so lean on `Message` for the full text when `AssetPath` alone is not enough. |

## What a failing scenario shows

Since 0.16.0. A mod's boot error used to be invisible from the scenario it broke: the log sat in
the scratch directory, and nothing in the failure pointed at it. When a scenario fails, its
output now ends with where the engine's log is and the `Error` and `Fatal` entries recorded since
the host booted:

```
[Atlas] server log: /tmp/atlas/6d0b8145a85c443ea3a2f1d007583bc4/Logs/server-main.log
[Atlas] 4 error(s) logged by the engine since the boot:
  Error [unknown] Syntax error in json file 'mymod:blocktypes/broken.json': Failed deserializing broken.json: ...
  Error [unknown] Exception: Could not convert string to double: very hard indeed. Path 'resistance'.
  ...
```

The entries are the ones `World.BootDiagnostics` holds, so the same `Source` rules apply. At most
five are listed, the first line of each message only (never its stack) and cut at 200
characters, then `and N more, see the log`. A host that logged no error gets the log line alone.
A passing scenario prints nothing. The host is shared by a class, so an error an earlier
scenario of the class caused is listed too.

Three failures print no report or only the log line, as designed:

- A watchdog failure usually prints the log line alone: a scenario that simply ran too long has
  typically logged no Error.
- The next scenario of a class whose host was abandoned after a watchdog failure prints no log
  line at all. It fails at once with `ServerCrashedException` before it reaches a host, so
  there is nothing to point at beyond the first scenario's own report.
- A boot refused by the staging check (two mods staged under one name, a second build of an
  assembly already loaded) leaves the scenario without a host, so it has no log line either: the
  error itself names what to change.

It rides the scenario's own output, the channel the isolation report uses: the "Standard Output
Messages" section of a failure in `dotnet test`'s console logger, the per-test output of the TRX,
the IDE's output pane and `atlas run`. The scratch directory behind the path is kept because the
class failed; see [[Troubleshooting]].

One boot failure needs no strict mode and no scenario to read the list: a staged mod the engine
refused to load because another build of its assembly was already loaded fails the boot with an
error of its own, built from these entries (see [[Mod Staging]]).

## Failing the boot outright

Reading the list is opt-in by nature: nothing fails unless a scenario asserts on it. To fail a
whole class's boot instead, with every offending entry named:

```csharp
[AtlasWorld(StrictBootDiagnostics = true)]
public class MyModScenarios : AtlasScenarioBase
{
    // any [AtlasScenario] here never runs if the boot logged a Warning-or-above entry
}
```

This throws `AtlasBootDiagnosticsException` at boot, before any scenario in the class runs, if
the engine logged anything at `Warning` level or above between the start of the boot and the
world becoming ready (the engine's tick-overload warning excepted, see above). Off by default,
so an existing class's boot behavior does not change until it opts in.

Validated by two real consumer projects with no regression: one project's full suite (30
scenarios) on all three 0.14.0 release candidates, with strict boot diagnostics exercised
against its own mod, and the other's 20 scenarios on vanilla and Stratum on rc.1 and rc.2.

## Allowing a deliberate warning

A mod that warns on purpose (boots unconfigured with defaults, say) can still turn strict mode
on for its class: declare what to ignore instead of turning the whole check off.

```csharp
[AtlasWorld(StrictBootDiagnostics = true)]
[AtlasAllowBootDiagnostic("boots unconfigured, using defaults", Level = "Warning", Source = "mymod")]
public class MyModScenarios : AtlasScenarioBase
{
}
```

`MessagePattern` (the one required, positional argument) is a regular expression matched
against `Message`; `Level` (`"Warning"`, `"Error"` or `"Fatal"`, in any case) and `Source`
narrow it further and default to "any" when left out. Stackable
(`[AtlasAllowBootDiagnostic(...)]` more than once, at either the class or the assembly level;
both apply, and an assembly-wide allowance is never lost at the class level) and additive only:
it never hides anything from `World.BootDiagnostics`, only from the strict check.

A `Level` that is anything else fails the class's boot with an `AtlasSetupException` naming the
attribute, the value, the class or assembly it is declared on, and the three accepted names.
Rules are only checked on a class with `StrictBootDiagnostics = true`, so a typo on a class
without strict mode shows up the first time strict mode is turned on.

## Booting without the assembly's mods

A test assembly that declares `[assembly: AtlasMods("path/to/MyMod")]` stages that mod for
every scenario class in the assembly. One class can opt out and boot a vanilla baseline
instead, useful for telling "is this warning from my mod, or does a clean engine already log
it" apart:

```csharp
[AtlasWorld(ExcludeAssemblyMods = true)]
public class VanillaBaselineScenarios : AtlasScenarioBase
{
    // boots with no mods at all, even though the assembly declares MyMod
}
```

Add `Mods = [...]` on the same attribute to boot a specific, narrower set instead of nothing:
only the assembly-wide set is excluded, never the class's own.

See [[Writing Scenarios]] for the full `[AtlasWorld]` attribute reference and the
`IWorldSession` surface table.
