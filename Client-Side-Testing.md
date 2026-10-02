# Client-Side Testing

Since 0.12.0, the client side of a mod is assertable with no client process. A test player
joined with `IWorldSession.JoinPlayer` rides the same in-memory dummy connection the game's own
singleplayer client uses, and that connection receives every packet a real client would; nothing
renders them, so the bytes wait in the connection's receive buffer. Atlas takes them out of that
buffer through the engine's own reader (`DummyTcpNetClient.ReadMessage()`) on every server pass,
stamping each with the tick it arrived in, and `ITestPlayer.Client` decodes them with the engine's
own serializer when a scenario reads. It keeps the highlight, particle, mod-channel, chat,
entity, player-data and player-group ones, so a scenario reads block highlights, particles,
mod-channel packets, chat lines, the entities the server sent and the player-groups listing
exactly as a client would have received them, and `ITestPlayer.Say` sends chat the way a real
client's chat box does. What this does not cover:
nothing renders, so there is no window, no GPU, and no dialog or hotkey to assert on. That is a
deliberate limit, not an oversight: Atlas runs no real client process at all, and the
[feasibility spike](https://github.com/Pixnop/Atlas/blob/main/docs/specs/2026-07-17-client-side-testing.md)
and its [September follow-up](https://github.com/Pixnop/Atlas/blob/main/docs/specs/2026-09-23-client-path-c.md)
measure why a real headless client is not shipped yet (see Where this is going, below).

The first consumer is a real mod's thermal overlay, driven from the server through
`HighlightBlocks(player, slot, ...)`, `SpawnParticles(...)` and a protobuf packet on its mod
channel: it asserts the whole overlay (54 highlighted blocks, packets, particles, command
replies) with zero client. The engineering record, tap point and engine symbol table are in
[docs/specs/2026-07-17-client-observations.md](https://github.com/Pixnop/Atlas/blob/main/docs/specs/2026-07-17-client-observations.md).

```csharp
[AtlasScenario]
public async Task Overlay_Should_HighlightHotBlocks_When_PlayerStandsNearOne()
{
    ITestPlayer player = await World.JoinPlayer("Tester");
    World.SetBlock("mymod:hotblock", player.Position.Offset(2, 0, 0));
    await World.Ticks(10);

    IReadOnlyList<HighlightedBlock> blocks = player.Client.Highlights(MyMod.OverlaySlot);
    Assert.NotEmpty(blocks);
    Assert.All(blocks, b => Assert.True(b.Rgba.R > 200));

    OverlayMessage message = Assert.Single(player.Client.Packets<OverlayMessage>(MyMod.ChannelName));
    Assert.True(message.Temperature > 0);
}
```

## The surface

`ITestPlayer.Client` is an `IClientObservations`: the subset of what the server sent that Atlas
decodes (highlights, particles, mod-channel packets, chat lines, and since 0.16 entity arrivals,
player world data and player-group listings); every other packet is dropped. Every member runs on
the game thread, like the rest of `ITestPlayer`, and every read first decodes whatever arrived
since the previous read, then answers.

| Member | Returns | Notes |
|---|---|---|
| `Highlights(int slot)` | `IReadOnlyList<HighlightedBlock>` | The slot's **current state**: the positions and colors of the last `HighlightBlocks` packet the server sent for that slot, in the order it sent them. The client replaces a slot's highlight on every packet and drops it when the packet carries no positions, so "latest packet wins, empty clears" is exactly what a client shows. Empty when nothing was ever sent for the slot. |
| `Particles()` | `IReadOnlyList<SpawnedParticles>` | A **history**: every particle spawn the server sent to the player since the join or the last clear, oldest first, whatever earlier reads returned. |
| `Packets<T>(string channel)` | `IReadOnlyList<T>` | Every message of type `T` the server sent on the mod network channel `channel`, oldest first, deserialized with the same protobuf serializer the engine uses for channel messages, since the join or the last clear. Channel and message ids are resolved through the server's own channel registry. Throws `ArgumentException` naming what the mod's server side must register when the channel or the type is unknown (before it reads anything, so a call that throws drains nothing). |
| `Chat()` | `IReadOnlyList<ReceivedChatLine>` | Every chat line the server sent to the player (`SendMessage`, group broadcasts, join announcements, command replies), oldest first, with its chat type and group id. **Cumulative**: everything since the join or the last `Clear()`, not since the last read. |
| `ChatLines()` | `IReadOnlyList<string>` | A projection of `Chat()` onto just the message text, same order, same clearing semantics. |
| `EntityArrivals()` | `IReadOnlyList<ReceivedEntity>` | Since 0.16. Every entity the server sent to the player, oldest first: one record per entity entry of every packet that carries entities, over three wire paths, duplicates kept. Each record has the entity id and type, the path, and the `Tick` and `Sequence` it arrived at. See [Which entities a client received](#which-entities-a-client-received). |
| `HasReceivedEntity(long entityId)` | `bool` | Since 0.16. Whether any of those records is for that entity: the union of the three paths. The member to assert with. |
| `PlayerData()` | `IReadOnlyList<ReceivedPlayerData>` | Since 0.16. Every player world-data packet the server sent, oldest first: the identity block for each other player, for the player itself (`IsSelf`), and the engine's "player left" broadcast (`IsDeparture`). |
| `HasReceivedPlayerData(string playerUid)` | `bool` | Since 0.16. Whether a record for that uid was captured, departures excluded. |
| `GroupListings()` | `IReadOnlyList<ReceivedGroupListing>` | Since 0.16. Every full player-groups listing, oldest first. One is sent on every join, so the first listing of a player is an empty positive control. A client replaces what it knows with a listing, so only a listing proves a group was dropped. |
| `GroupUpdates()` | `IReadOnlyList<ReceivedGroupUpdate>` | Since 0.16. Every single-group update: a group created, an invitation or acceptance, a rename. A client only adds or replaces a group on one. |
| `Clear()` | `void` | Forgets everything captured so far, parked undecoded packets included; the next reads only reflect what the server sends from now on. `Sequence` keeps counting across it. |

`World.CurrentTick` (since 0.16) is the unit of the `Tick` on the new records: the harness tick
count, the same one `World.Ticks` and `World.Until` count in. It belongs to the host and
restarts at 0 when a new host boots (`RestartWorld`, `FreshWorld`, or a rollback that had to
recycle the host).

Only the TCP stream is captured: messages sent over a UDP mod channel (`RegisterUdpChannel`)
and the engine's own UDP traffic (entity positions) are not observed.

`Packets<T>` is not limited to a mod's own channel: matching is by full type name against
whatever channel name is passed, and the game registers its own channels with the same
`RegisterChannel`/`RegisterMessageType` calls a mod's server side does, so the same call
reads them. The `worldmap` channel is one: the server sends a `MapLayerUpdate`
(`Vintagestory.GameContent`) whose `Maplayers` entries carry each map layer's own bytes,
keyed by the layer's registered code (`"waypoints"` for the player-set-marker layer), and
those bytes decode the way the client's own waypoint layer reads them. `MapLayerUpdate`,
`MapLayerData` and `Waypoint` live in `Mods/VSEssentials.dll`, not in `VintagestoryAPI.dll`, so
the scenario project needs one more reference next to the one from [[Getting Started]]:

```xml
<Reference Include="VSEssentials">
  <HintPath>$(VINTAGE_STORY)\Mods\VSEssentials.dll</HintPath>
</Reference>
```

```csharp
// using Vintagestory.API.Util;
// using Vintagestory.GameContent;

player.Client.Clear();
await player.ExecuteCommand("/waypoint add red Camp");

MapLayerUpdate update = player.Client.Packets<MapLayerUpdate>("worldmap")
    .Last(u => u.Maplayers.Any(l => l.ForMapLayer == "waypoints"));
MapLayerData waypointLayer = update.Maplayers.Single(l => l.ForMapLayer == "waypoints");
List<Waypoint> waypoints = SerializerUtil.Deserialize<List<Waypoint>>(waypointLayer.Data);
```

The server sends the player's whole waypoint list again on every add, modify or remove, and
nothing on join, which is why the sample clears first and takes the last update that carries
the layer. Other layers share the channel (the ores layer sends its own updates on it), so
asserting `Assert.Single` on the raw packet list holds only until a second one arrives.

### The records

`HighlightedBlock(BlockPos Pos, int Color)`: one highlighted position, dimension included.
`Color` is the packed int exactly as the sender passed it, assigned per position the way the
client's highlight renderer does: one color per position when at least as many colors as
positions were sent (and more than one), otherwise the first color for every position; `0`
when no colors were sent at all (a real client then draws its own default). Mode, shape and
scale are not lifted.

`SpawnedParticles(string ProviderClassName, IParticlePropertiesProvider Provider, Vec3d
Position, Vec3f Velocity, float Quantity, int Color)`: one spawn. `Provider` is the particle
provider rebuilt from the packet exactly as a client rebuilds it, the escape hatch for every
property not lifted (life length, gravity, size, model, the `Add*` extents). For the `simple`
provider (what every `World.SpawnParticles(quantity, color, minPos, maxPos, ...)` overload
builds) the lifted values are the deterministic anchors the sender passed: `Position` is
`minPos`, `Velocity` is the minimum velocity, `Quantity` is `quantity`, `Color` is the packed
color; the provider's own `Pos`, `Quantity` and `GetVelocity` randomize within the extents on
every call, which is why the anchors are lifted instead. Other providers get their own `Pos`,
`GetVelocity` and `Quantity` read once at decode, and `Color = 0`, because block, item and
advanced providers resolve their color from client-side textures no server-side decode can know.

`ReceivedChatLine(string Message, EnumChatType Type, int GroupId)`: one chat line, decoded the
same way a client's `HandleChatLine` does. `Type` is the engine's own `EnumChatType`
(`OwnMessage`, `OthersMessage`, `Notification`, `JoinLeave` for a join or leave announcement, and
so on), read straight off the packet, so a scenario can filter a join announcement out of a
mod's own chat traffic without guessing at message text:

```csharp
ITestPlayer first = await World.JoinPlayer("Tester");
await World.JoinPlayer("SecondPlayer");

Assert.Contains(first.Client.Chat(), line => line.Type == EnumChatType.JoinLeave);
```

`GroupId` is the chat group the line was sent to (`GlobalConstants.GeneralChatGroup` for a
broadcast to everyone, a player group's own id for a group message).

The 0.16 records, all in `Atlas.Api`, with no engine packet type in them (a consumer only needs
`VintagestoryAPI.dll`):

| Record | Fields |
|---|---|
| `ReceivedEntity` | `EntityId`, `EntityType` (the short form `Entity.Code.ToShortString()` reads: `"chicken-rooster"`, `"mymod:thing"`), `Path` (`EntityArrivalPath`: `TrackedRange` = packet 33, `Spawn` = 34, `JoinList` = 40), `Tick`, `Sequence` |
| `ReceivedPlayerData` | `PlayerUid`, `PlayerName` (empty on the partial packets a player gets about itself early in its join), `EntityId`, `ClientId`, `GameMode`, `IsDeparture` (client id -99), `IsSelf` (the uid is the receiving player's own), `Tick`, `Sequence` |
| `ReceivedPlayerGroup` | `Uid` (the same number space as `ReceivedChatLine.GroupId`), `Name`, `OwnerUid`, `Membership` (`EnumPlayerGroupMemberShip`) |
| `ReceivedGroupListing` | `Tick`, `Sequence`, `Groups` (the listing's groups in the server's order, read-only) |
| `ReceivedGroupUpdate` | `Tick`, `Sequence`, `Group` |

Chat history, inventories, privileges and the rest of those packets' bodies are not kept.

### `Tick` and `Sequence`

`Tick` is the value of `World.CurrentTick` during the pass whose drain found the packet in the
player's receive buffer, or at the read when a read found it first. It is an arrival stamp, exact
to one pass, not a send stamp: a packet the server sent at tick T carries T or T + 1.

- It carries **T + 1** when the scenario sent it between two passes (which is where scenario code
  runs), or when a tick listener registered after Atlas's sent it, or the engine's main-thread
  task queue did.
- It carries **T** when a listener registered earlier sent it (an `Until` predicate included), or
  when the scenario read before the next pass.

`Sequence` is the position in the total order the player received everything in, across every
kind of packet, starting at 0 at the join and never reset by `Clear()` or a rollback restore.
Order by `Sequence` and use `Tick` for windows: `Tick` never decreases as `Sequence` grows, but
every packet of a pass shares it. The records of one packet (an entity batch) share its `Sequence`
and keep the packet's own order. The four older kinds (highlights, particles, mod-channel packets,
chat lines) carry neither.

### `Color` versus `Rgba`

Both records expose the raw packed `Color` and a decoded `Rgba` (`R`, `G`, `B`, `A`, 0 to 255
each), and the decode is the reason `Rgba` exists: the engine's two effect renderers do not
read the packed int the same way, and the difference is in the renderers, not the packets.
Block highlights are written verbatim into the mesh's RGBA vertex bytes, so red is the LOWEST
byte (the `ColorUtil.ColorFromRgba(r, g, b, a)` layout, `Rgba.FromRgba`). Particles reach the
shader as (blue, green, red, alpha) from the low bytes, so red is bits 16 to 23 (the
`ColorUtil.ToRgba(a, r, g, b)` layout, `Rgba.FromArgb`). Both were verified by decompile on
1.21.7, 1.22.0 and 1.22.7, and `HighlightedBlock.Rgba` and `SpawnedParticles.Rgba` each apply
the layout their packet kind renders with.

So `Assert.Equal(255, player.Client.Highlights(slot)[0].Rgba.R)` is right without knowing the
quirk, and a scenario that computed its expected color with `ColorUtil` can compare the raw
`Color` ints instead. A mod that packs a highlight color with `ToRgba` or a particle color with
`ColorFromRgba` renders the wrong channels in the game, and `Rgba` reads back exactly the
channels the client would draw, so the mismatch shows up in the test.

### Clearing rules

- `Clear()` is explicit and forgets everything captured so far, the packets taken out of the
  buffer but not yet decoded included (they are dropped without being decoded, so a `Clear()`
  never throws). `Sequence` keeps counting.
- A `RollbackWorld` restore clears the observations: the world state rewound, so anything
  captured before the rewind would mislead. It does exactly what `Clear()` does. Atlas hooks the
  same `atlas:rollback:restored` event-bus moment a cooperating mod uses to resync its own
  in-memory state (after the SaveGame restore, before any chunk column reloads); whatever the
  server sends after the restore is captured normally, and on 1.22.3 that is the restored
  player's own player data and nothing else: **the entities and the group listings are not sent
  again**. Players joined before the snapshot survive the restore with their `ITestPlayer` and
  its `Client` intact.
- A `FreshWorld` recycle boots a new host, so `JoinPlayer` returns new players with empty
  observations; nothing carries over by construction.
- A player that left or was kicked keeps what it received, readable and frozen: nothing changes
  its observations afterwards, a later restore included. A player the restore itself removes is
  cleared by that restore like the others, then frozen.

## `Say`: speaking as the player

`ITestPlayer.Say(message)` sends a chat line the way a real client's chat box does: the exact
`Packet_Client` a client builds, over the player's own dummy connection. A leading `/` runs a
command through the server's normal chat path (privileges, rate limiting, the works); a plain
line goes through the same broadcast-and-echo path a typed message does. Either way the
server's real dispatch runs with the joined `IServerPlayer` behind it, so a handler's reply
comes back through that player's connection and lands in `Client.ChatLines()` like any other
capture.

```csharp
await player.Say("/mymod overlay on");
Assert.Contains(player.Client.ChatLines(), line => line.Contains("Overlay enabled"));

await player.Say("hello from the test player");
Assert.Contains(player.Client.ChatLines(), line => line.Contains("hello from the test player"));
```

This is what `IWorldSession.ExecuteCommand` cannot give a scenario. `ExecuteCommand` runs the
command with a synthetic console caller and captures its return value, which is exactly right
for asserting a `CommandResult`; but that caller carries no player, so any reply the handler
routes through the calling player (`args.Caller.Player.SendMessage`, or the engine's own
status-message echo, which targets the same) has nowhere to land. `Say` runs the command as the
joined player actually is, privileges included.

A joined test player is admin by default, not restricted: it rides the same dummy-socket path
real singleplayer does, and the engine hands every such connection its highest-privilege role
(`IsSinglePlayerClient`), independent of the server's own configured default role. A test that
wants to see a privilege refusal downgrades first, with `player.Player.SetRole("suplayer")` for
the ordinary survival role (`chat`, no server-admin privileges), then restores it the same way.
That downgrade does not stick: every later call of `GetOrCreateServerPlayerData` for this
player's uid puts it straight back on the highest-privilege role, silently undoing it. The
engine makes that call when the player rejoins, when a mod grants, revokes or denies a
privilege for it, or removes a denial, through `IPermissionManager`, and in these commands:
`/self role`, `/group create` and, with this player as the target, `/op`, `/player <name> role`,
`/player <name> privilege grant|revoke|deny|removedeny`, `/player <name> whitelist add|remove`
and `/whitelist add|remove` (the latter only once it goes on to change the list). The commands
that set a role, `/op` (which names `admin`) and `/player <name> role <code>`, fetch first and
then assign the role they name, as `SetRole` itself does, so they end on that role: run from the
console, `/player <name> role suplayer` is another way to downgrade. Only the query form
`/player <name> role`, with no role, and a change the engine refuses (for example the restored
role is the one named, the caller targets itself, or a player caller's own role is too low for
the change) leave the player on the highest-privilege role. `/player <name> wipedata` does not
fetch, but it drops the record the live player still holds: the player keeps its current role
until it rejoins, and any later fetch, `SetRole` included, creates and changes a new record the
live player does not read. The other `/player` subcommands, and a command aimed at another
player, leave the role alone. A downgraded player reaches the handler of
`/self role` (which then reports the restored role) and of `/group create`; the rest need
`grantrevoke` or `whitelist`, which the stock roles below admin lack, so they are refused first
and change nothing.

`ITestPlayer.ExecuteCommand(command)` is the third way to run a command, and the one that
combines what the other two give separately: like `Say`, it runs as this player, privileges,
position and entity included; like `IWorldSession.ExecuteCommand`, it calls the engine's command
dispatch directly and returns a `CommandResult`, with no network round trip and no 100-tick
bound. It returns the command's final result: a command whose argument parsing goes async
reports `Deferred` first and calls back again once the handler has run, and only that final
callback completes the task, so the result is never `Deferred` (a hand-built helper that returns
on the first callback can stop at it). What it does not do is capture a reply the handler sends back through
`args.Caller.Player.SendMessage`; that still needs `Client`, the same as `Say`.

**The wait guarantee.** `Say` does not return as soon as the bytes are queued. It waits for the
two hops the send itself does not cover: the engine parses inbound packets on a background
thread, a cross-thread hop whose latency is wall-clock, not tick, bounded (a fixed tick wait
here measured flaky under a loaded run), so `Say` polls that thread's inbound queue down to
zero; then the game thread dispatches the parsed packet on its next pass, a genuinely
tick-bounded hop, so `Say` waits a fixed 2 ticks for it. The reply produced by that dispatch
is already in the connection's receive buffer when `await player.Say(...)` completes, so a
read on `Client` right after it sees the reply with no further wait and no `World.Until`
loop on the caller's side.

## What a mod must expose

Nothing in the mod needs to know about Atlas, but a few things have to be public and stable
for a scenario to name them:

- **Message types, registered symmetrically.** The channel message classes as public types
  with `[ProtoContract]`/`[ProtoMember]`, registered on the server side in `StartServerSide`
  with `RegisterChannel(name)` then `RegisterMessageType<T>()`, in the same order on both sides
  (the engine hands out message ids in registration order, so the server knows every name and
  type a client would). The scenario project references the mod project for the type;
  matching is by full type name, so the copy of the mod dll the game's ModLoader loads is fine.
- **A slot constant.** One `public const int` per highlight slot (`OverlaySlot = 7`), never a
  literal at the call site, so `Highlights(MyMod.OverlaySlot)` and the mod refer to the same
  number.
- **Stable channel names.** The channel name as a public constant (`ChannelName = "mymod"`),
  so `Packets<T>(MyMod.ChannelName)` cannot drift from what the server registers.
- **Colors packed the way the effect renders.** `ColorFromRgba` for highlights, `ToRgba(a, r,
  g, b)` for particles; `Rgba` then reads back the intended channels.
- **Particles through `SimpleParticleProperties`** (the `World.SpawnParticles` overloads)
  expose position, velocity, quantity and color deterministically; a custom provider is still
  captured and rebuilt, with its own values.
- **TCP channels only.** A UDP channel (`RegisterUdpChannel`) is not captured.

## Which entities a client received

`EntityArrivals()` and `HasReceivedEntity(id)` exist to answer one question, "did this player's
client ever get that entity", and the answer is only trustworthy if you know where entities
reach a client. Measured on 1.20.12, 1.21.7, 1.22.3 and 1.22.7:

| Path | Packet | What it carries | Version notes |
|---|---|---|---|
| `TrackedRange` | 33, one entity | An existing entity entering the client's tracked range, a player returning into range, and the observer's own entity. For a player entity it comes after that player's `PlayerData` record | Same on every version. Arrives **1 to 6 passes** after a spawn and **7 to 31 passes** after a return into range, never in the pass the entity became visible |
| `Spawn` | 34, a batch | Fresh spawns, queued per client | A vanilla bug in the engine's spawn queue (`PhysicsManager.PrepareEntitySpawns`) makes it reach only the **first third of the connected clients**; the others get the same entity as 33. For a player entity it comes before that player's `PlayerData` record |
| `JoinList` | 40, a list | On 1.22.x, the joining player's own entity, sent to him. On 1.21.x and 1.20.x, also the entity of every player already connected, sent to the joiner, and an existing player's entity re-sent to the others when somebody joins | **Differs by version.** On 1.21.x and 1.20.x it reaches an observer with no range or spawn event at all |

No entity travels in a chunk packet on 1.21.x and 1.22.x. On 1.20.x the chunk packet can carry
entities, none was seen, and Atlas does not decode them.

Three things follow, and they are why `Path` is a diagnostic and `HasReceivedEntity` is the
member to assert with:

- **Assert on the union.** Which path serves which client is the engine's business, and packet 34
  skips two thirds of the clients: an observer that never saw a 34 is normal, and the same entity
  arrives as a 33 a few passes later.
- **Duplicates are real.** An entity can arrive as 33 and 34 in the same pass, and a player's own
  entity arrives twice, as 40 at the join and as 33 a few passes later. Count records only if you
  mean to.
- **The order between a player's `PlayerData` record and his entity is not stable.** It differs
  by path (first on 33, after the entity on 34). Do not assert on it.

### Asserting that a client never received an entity

An absence assertion ("the observer never receives the hidden player's entity until he
unvanishes") is easy to get wrong in a way that passes. The recipe:

1. **Wait long enough.** At least **31 passes** after the entity could have been sent: the spawn
   or the return into range. A wait of a few ticks proves nothing, because the tracked-range path
   is that slow.
2. **Keep a positive control.** The same assertion must flip to "received" when the condition
   lifts (the player unvanishes, the observer teleports into range), and the scenario must
   check that it does. Without it, an observer that was never listening looks identical to one
   that was.
3. **Use the union of the paths.** `HasReceivedEntity`, not a filter on `Path`.
4. **Not right after a rollback.** A `RollbackWorld` restore empties the stores, and the server
   does not send the entities again: "never received" checked just after a restore holds for the
   wrong reason. Capture the baseline after the restore, or `Clear()` and provoke a fresh send.

The engine E2E suite exercises exactly this shape with a creature that spawns out of range:

```csharp
ITestPlayer observer  = await World.JoinPlayer("Observer");
ITestPlayer neighbour = await World.JoinPlayer("Neighbour");

// The neighbour goes far away and a chicken spawns next to him, out of the observer's range.
BlockPos far = World.Spawn.Offset(700, 0, 0);
await neighbour.TeleportTo(far);
Entity chicken = World.SpawnEntity("game:chicken-rooster", far.Offset(2, 1, 2));

// The control, first: the neighbour is in range, so the chicken must reach him. This proves the
// machinery was listening the whole time.
await World.Until(() => neighbour.Client.HasReceivedEntity(chicken.EntityId));

await World.Ticks(60);                                  // more than the slowest measured arrival, 31 passes
Assert.False(observer.Client.HasReceivedEntity(chicken.EntityId));

// The condition lifts: the observer goes into range, and the same entity must now arrive.
await observer.TeleportTo(far.Offset(-2, 0, -2));
await World.Until(() => observer.Client.HasReceivedEntity(chicken.EntityId));
```

For a hidden player the shape is the same: he must be hidden before anything could have reached
the observer (join the observer first, hide the player, then bring him into range), the wait
covers the slowest path, and the check that he arrives once the mod shows him again is the
control.

The same shape serves the player-groups listing: `GroupListings()` always has a first, empty
entry from the join to use as the control, `GroupUpdates()` shows a group being added, and the
next `GroupListings()` entry is what proves a group was dropped (a client replaces its groups
with a listing and only adds or replaces on an update).

## Usage notes

**`Particles()` is a history, `Highlights(slot)` is current state.** Every spawn the player
received since the last clear is in `Particles()`, oldest first; count them, or `Clear()`
between phases of a scenario. `Highlights(slot)` only ever holds the last packet for the slot,
because that is all a client holds: a mod that re-sends the slot every tick shows one list, not
an accumulation, and a mod that sends an empty highlight to clear the slot shows an empty list.

**The send is synchronous, so waiting on the observation side buys nothing.** The send enqueues
the packet in the receive buffer at once, so a server call followed by a read on the same tick
decodes and sees it, as long as the engine actually sent it. Putting `World.Ticks(n)` or a
`World.Until` between the send and the read changes what the `Tick` stamp of a new record says
(see [`Tick` and `Sequence`](#tick-and-sequence)), not whether the packet is there; the only
reason to wait is for the server itself to send the packet in the first place (a mod that
reacts on its next tick listener, a periodic broadcast, the particle gate below, the engine's
own entity paths above). And a second read a few ticks later sees the same lists plus whatever
arrived in between, never a "settled" version of the first.

**Reads are cumulative, not incremental.** `Chat()`, `ChatLines()`, `Particles()` and
`Packets<T>` return everything captured since the join or the last `Clear()`, not since the last
read, and `Highlights(slot)` keeps each slot's latest state the same way. A scenario that wants
a window calls `Clear()` first, acts, then reads. The join itself sends chat lines (the welcome
notification, join announcements), so the first read after `JoinPlayer` already has them.

**The drain is exclusive: a side reader of the receive buffer sees nothing.** Since 0.16 a
tick listener per test player empties the connection's receive buffer
(`DummyTcpNetClient.ReadMessage()`) on every server pass, whether or not a scenario reads
`player.Client`, and it is the only consumer. A helper that peeks at that buffer by reflection
finds it empty every time, so an assertion there that a packet is absent passes for the wrong
reason, and its positive control, a case where the packet is known to arrive, fails at once.
That is on purpose: before 0.16 the same helper saw packets only until a `Client` read came
first, and a position or count it saved before that read was stale afterwards, so the same
assertion passed or failed depending on the order of two reads. Move such a helper to the
observations: `EntityArrivals()` and `HasReceivedEntity` for entity spawns, `PlayerData()`,
`GroupListings()` and `GroupUpdates()` for the player and group packets, `Chat()` and
`Packets<T>` for the rest. Every packet kind they do not cover is still decoded and dropped.

**A packet that fails to decode is reported once, and the ones behind it survive.** Packets are
decoded when a scenario reads. If one cannot be decoded, the read throws a single
`InvalidOperationException` naming the packet id, its `Tick` and its `Sequence`, with the
original exception inside, after decoding everything else. The failed packet is dropped, so the
next read succeeds.

**Undecoded packets are kept until a read or a `Clear()`.** There is no cap, as there was none
on the engine's own queue: a join leaves about 2 MB parked, and a window of 300 passes with three
players streaming chunks about 5 to 6 MB. A long scenario that streams a lot to a player and
never reads it should call `Clear()` from time to time.

**`MeasureTicks` includes the drain.** The listener runs inside the server pass, so it is inside
a `MeasureTicks` window: it only dequeues, measured at about 1 microsecond and under 0.25 KB per
pass for three players on 1.21.7 and 1.22.3, below the millisecond resolution of `BusyTime`. A
`Client` read made inside the window (in an `Until` predicate, say) decodes on the game thread and
counts in `AllocatedBytes`, as it always did.

**A scenario that never reads holds only the kinds Atlas decodes.** Atlas takes each test
player's packets out of the connection's receive buffer on every server pass, whether or not the
scenario reads, and drops at once every packet of a kind it does not decode: chunks, entity
positions and attributes, the calendar, and the rest of what a client is sent. The UDP queue that
every test player of a host shares is emptied on every pass too, and nothing in it is
observable. What stays is the decoded kinds, as undecoded bytes until a read or a `Clear()`, with
no cap: highlights, particles, mod-channel packets and chat lines, and the entity, player-data
and group packets. On vanilla most of it is mod-channel packets of the game's own channels
(Atlas keeps every channel, because `Packets<T>` can ask for any registered one): one player
with 100 hens nearby kept about 0.5 MB over 3000 passes, about 100 seconds, roughly 0.4 MB a
minute, where the same run held 3.6 MB of TCP messages and 17.7 MB of UDP packets before. A long
scenario that never reads should still call `Clear()` from time to time.

**Particles only flow once the player's chunk streams.** The engine only sends a spawn to
playing clients that were already sent the chunk at the spawn position, and chunk streaming to
a freshly joined player settles over the ticks after `JoinPlayer` returns. A scenario that
spawns right after the join can therefore see nothing, not because the capture missed it but
because the server never sent it. Trigger the spawn once per tick inside `World.Until` until
one lands (the engine E2E suite uses this exact pattern):

```csharp
await World.Until(() =>
{
    World.Api.World.SpawnParticles(5f, color, minPos, maxPos, minVelocity, maxVelocity, 1.5f, 0.25f);
    return player.Client.Particles().Count > 0;
});

SpawnedParticles spawn = player.Client.Particles()[0];
Assert.Equal(minPos, spawn.Position);
Assert.Equal(5f, spawn.Quantity);
Assert.Equal(new Rgba(255, 10, 20, 200), spawn.Rgba);
```

For a mod that spawns on its own schedule, `await World.Until(() => player.Client.Particles().Count > 0)`
is enough: the wait is for the chunk to stream and the mod's next spawn, not for the capture.

## Where this is going

`ITestPlayer.Client` is the second of the three tiers in issue #100. The first tier, a real
client with no window joined to the embedded server (hotkeys triggered by code, open dialogs
and their text, a screenshot for review), was explored in a feasibility spike and is not
shipped. The spike found that an in-process stub of the client platform is not viable (the
renderer calls OpenGL directly from about 130 sites the platform abstraction never covers),
and that the real client CAN join the server as a subprocess under a virtual display with
software rendering: measured live, in-world in fourteen seconds, with a real framebuffer to
screenshot. What stops it from shipping is the client's login gate rather than the rendering:
a fresh test data path has no session key, and the client only honors `--connect` once a login
has been cached. The request for a supported way around that,
[VintageStory-Issues#10012](https://github.com/anegostudios/VintageStory-Issues/issues/10012),
was closed as not planned on 2026-09-04 by a community triager redirecting feature requests to
the [suggestions forum](https://www.vintagestory.at/forums/forum/5-suggestions/), so that route
is still open and nothing has been ruled out. Until a supported login path exists, tier 1 stays
parked and `ITestPlayer.Client` (tier 2), documented above, is the shipped surface. The full
record, spike measurements included, is
[docs/specs/2026-07-17-client-side-testing.md](https://github.com/Pixnop/Atlas/blob/main/docs/specs/2026-07-17-client-side-testing.md).

Meanwhile the client-only parts of a mod (dialog text, hotkey handlers) are best kept behind a
testable seam: a pure function of the received packet is unit-testable without any client, and
the packet itself is what `Packets<T>` already hands a scenario.
