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

The samples on this page need `using Atlas.Api;` (for `ITestPlayer`, and for
`BlockPos.Offset(int, int, int)`, which is `Atlas.Api.BlockPosExtensions.Offset`: the engine's own
`BlockPos.Offset` takes a `BlockFacing`, so without the using the three-integer call does not
compile).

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
decodes (highlights, particles, mod-channel packets, chat lines, and since 0.16 entity arrivals
and departures, player world data and player-group listings); every other packet is dropped as it
arrives, without being decoded. Every member runs on the game thread, like the rest of `ITestPlayer`, and every read first decodes whatever arrived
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
| `EntityDepartures()` | `IReadOnlyList<ReceivedEntityDeparture>` | Since 0.16. Every entity the server told the player is gone (packet 36), oldest first: one record per entity of every despawn packet, with the engine's reason when the packet carries one, and the `Tick` and `Sequence` it arrived at. See [Which entities a client still knows](#which-entities-a-client-still-knows). |
| `KnowsEntity(long entityId)` | `bool` | Since 0.16. Whether the last thing the server told the client about that entity is an arrival: it arrived, over any path, and has not departed since. The client's present state, which is not what `HasReceivedEntity` says (that one is "received since the last `Clear()`", and stays true after a departure). Not reset by `Clear()` or a restore. |
| `PlayerData()` | `IReadOnlyList<ReceivedPlayerData>` | Since 0.16. Every player world-data packet the server sent, oldest first: the identity block for each other player, for the player itself (`IsSelf`), and the engine's "player left" broadcast (`IsDeparture`). |
| `HasReceivedPlayerData(string playerUid)` | `bool` | Since 0.16. Whether a record for that uid was captured, departures excluded. |
| `GroupListings()` | `IReadOnlyList<ReceivedGroupListing>` | Since 0.16. Every full player-groups listing, oldest first. One is sent on every join, so the first listing of a player is an empty positive control. A client replaces what it knows with a listing, so only a listing proves a group was dropped. |
| `GroupUpdates()` | `IReadOnlyList<ReceivedGroupUpdate>` | Since 0.16. Every single-group update: a group created, an invitation or acceptance, a rename. A client only adds or replaces a group on one. |
| `UnreadPackets` | `int` | Since 0.16. How many packets of the decoded kinds the player holds that no read has decoded yet: parked by the per-pass drain, waiting for a read or a `Clear()`. Reading it drains nothing, decodes nothing and allocates nothing. Zero after a read, a `Clear()` or a restore, and zero right after `JoinPlayer` too: the join's own packets are counted a pass or two later (see [A scenario that never reads](#usage-notes)). The better proxy for the memory a player holds. |
| `UnreadBytes` | `long` | Since 0.16. The serialized size, in bytes, of those same packets as the server sent them, and nothing else: the memory they occupy is larger (see [A scenario that never reads](#usage-notes)). |
| `Clear()` | `void` | Forgets everything captured so far, parked undecoded packets included; the next reads only reflect what the server sends from now on. `Sequence` keeps counting across it. **`KnowsEntity` is not reset by it**, unlike every other store on this interface (see [Clearing rules](#clearing-rules)). |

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
| `ReceivedEntityDeparture` | `EntityId`, `Reason` (`EnumDespawnReason?`: null when the packet carries none for that entity, which vanilla never does), `Tick`, `Sequence` |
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
  buffer but not yet decoded included (they are dropped without being read, so a `Clear()` never
  throws). `Sequence` keeps counting. **`KnowsEntity` is not reset by `Clear()`, unlike every other
  store.** It is the client's present state and not a capture, so `Clear()` applies the entity
  packets it drops to it first and leaves the answers as they stand: a `Clear()` before the event
  under test cannot make an entity the client holds look unknown. Nothing resets it. It changes
  only when the server tells the client about an entity, an arrival adding it and a departure
  removing it, and a new player starts with none. Right after a `Clear()`, `HasReceivedEntity(id)`
  is false for an entity the client still holds while `KnowsEntity(id)` is true, and a wait for
  `!KnowsEntity(id)` on such an entity ends only on a real departure.
- A `RollbackWorld` restore clears the observations: the world state rewound, so anything
  captured before the rewind would mislead. It does exactly what `Clear()` does. Atlas hooks the
  same `atlas:rollback:restored` event-bus moment a cooperating mod uses to resync its own
  in-memory state (after the SaveGame restore, before any chunk column reloads); whatever the
  server sends after the restore is captured normally, and on 1.22.3 that is the restored
  player's own player data and nothing else: **the entities and the group listings are not sent
  again**, while the entities the restore removed are despawned a few passes later, which leaves
  departures with no arrival in the stores to pair them with (`KnowsEntity` answers anyway). Players joined before the snapshot survive the restore with their `ITestPlayer` and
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

### Roles at join

`JoinPlayer` takes no role, and none can be given to it: the engine puts a dummy-socket player
back on the highest-privilege role at three points of its own join, all keyed on the
`IsSinglePlayerClient` check from above. When the player's role record is created
(`PlayerDataManager.GetOrCreateServerPlayerData`, called as the player object is built), when it
handles the join request (`HandleRequestJoin`, first thing), and in its own `PlayerJoin` handler,
which fetches the record again. A record created before the join, or a `SetRole` before it, is
overwritten by the first of them, so there is no point before the first packets at which a role
can be fixed. The check cannot be flipped for the join either: the same `IsSinglePlayerClient`
skips auth, wires the player to the dummy UDP server, exempts it from ping timeouts and lifts the
view-distance cap, so changing it changes much more than the role. The sequence is the
same on 1.21.7 and 1.22.7.

What works is lowering the role inside a `PlayerJoin` handler, which the engine runs after all
three. Everything the server works out from the player's role from then on uses the lower one:
the privileges it sends the player, the chat lines and broadcasts a later handler addresses to
it, and whatever a mod filters for it while chunks and entities stream once the player is
`Playing`. The packets sent before that point (the level, the assets and the player entities)
are not built from the role by the engine's own code. A privacy scenario that needs an observer
that was never privileged:

```csharp
void LowerRole(IServerPlayer joiner)
{
    if (joiner.PlayerName == "Observer")
    {
        joiner.SetRole("suplayer");
    }
}

World.Api.Event.PlayerJoin += LowerRole;
ITestPlayer observer;
try
{
    observer = await World.JoinPlayer("Observer");
}
finally
{
    World.Api.Event.PlayerJoin -= LowerRole;
}

Assert.Equal("suplayer", observer.Player.Role.Code);
```

Two limits, both the engine's:

- **Order.** Handlers run in subscription order, and the mod under test subscribed its own
  `PlayerJoin` handler when the server booted, before any scenario could. That handler still
  sees the joiner as admin. A mod that decides something about the joiner from its role inside
  its join handler is therefore not tested as a non-privileged join by this recipe, only the
  things the mod does later are.
- **It lasts until the engine next fetches the record.** The calls listed above (a privilege
  grant, revoke or deny for the player, `/op` on it and the rest) put the player back on the
  highest-privilege role.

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
reach a client. The map below is the vanilla engine's, measured on 1.20.12, 1.21.7, 1.22.3 and
1.22.7; a fork can send an entity by another path, see [On a fork](#on-a-fork-that-batches-entity-packets).

| Path | Packet | What it carries | Version notes |
|---|---|---|---|
| `TrackedRange` | 33, one entity | An existing entity entering the client's tracked range, a player returning into range, and the observer's own entity. For a player entity it comes after that player's `PlayerData` record | Same on every version. Arrives some passes after a spawn or a return into range: usually within about ten (**1 to 6 passes** after a spawn, **0 to 9** after a return were measured), sometimes far more (**29 to 38 passes** in 3 rounds out of 20 on one run, 31 earlier with several observers), so there is no upper bound to count on |
| `Spawn` | 34, a batch | Fresh spawns, queued per client | A vanilla bug in the engine's spawn queue (`PhysicsManager.PrepareEntitySpawns`) makes it reach only the **first third of the connected clients**; the others get the same entity as 33. For a player entity it comes before that player's `PlayerData` record |
| `JoinList` | 40, a list | On 1.22.x, the joining player's own entity, sent to him. On 1.21.x and 1.20.x, also the entity of every player already connected, sent to the joiner, and an existing player's entity re-sent to the others when somebody joins | **Differs by version.** On 1.21.x and 1.20.x it reaches an observer with no range or spawn event at all |

No entity travels in a chunk packet on 1.21.x and 1.22.x. On 1.20.x the chunk packet can carry
entities, none was seen, and Atlas does not decode them.

Three things follow, and they are why `Path` is a diagnostic and `HasReceivedEntity` is the
member to assert with:

- **Assert on the union.** Which path serves which client is the engine's business, and packet 34
  skips two thirds of the clients: an observer that never saw a 34 is normal, and the same entity
  arrives as a 33 a few passes later.
- **Duplicates are real.** An entity can arrive as 33 and 34 in the same pass, and on vanilla a
  player's own entity arrives twice, as 40 at the join and as 33 a few passes later. Count records
  only if you mean to.
- **The order between a player's `PlayerData` record and his entity is not stable.** It differs
  by path (first on 33, after the entity on 34). Do not assert on it.

### On a fork that batches entity packets

The path map describes vanilla. A fork can send the same entity another way: Stratum, for one,
groups the entities entering a client's range into one packet 40 per client where vanilla sends a
packet 33 each. What such a build shows, measured on 1.22.7 with three players:

- Packet 33 never appears, so `TrackedRange` is never the path, and `JoinList` (the member keeps
  its vanilla name, its value 40 is the contract) is also the path of every entity that entered
  the range. Read it as "arrived in a list packet".
- A player's own entity arrives twice, both times through packet 40, never through 33.
- One packet 40 carries every connected player's entity, not only the joining player's own, and
  its records share one `Sequence`.

Nothing in the recipe below changes: the union of the paths is still what to assert on.

### Asserting that a client never received an entity

An absence assertion ("the observer never receives the hidden player's entity until he
unvanishes") is easy to get wrong in a way that passes. The recipe:

1. **Wait generously.** After the entity could have been sent (the spawn or the return into
   range), give it a window of tens of passes: arrivals usually come within about ten, and 38 is
   the slowest seen (see the table), but nothing bounds it. A wait of a few ticks proves nothing.
   60 passes has covered every measurement so far, as a margin and not as a bound. Count the
   window from the pass the entity could have been sent, not from the return of `JoinPlayer`,
   which returns 5 to 6 passes after the joiner's entity reached the other clients and so
   overcounts by that much.
2. **Keep a positive control.** No wait proves an absence, so the assertion is "the control
   arrived and this did not, in the same window". The same assertion must also flip to "received"
   when the condition lifts (the player unvanishes, the observer teleports into range), and the
   scenario must check that it does. Without it, an observer that was never listening looks
   identical to one that was.
3. **Use the union of the paths.** `HasReceivedEntity`, not a filter on `Path`.
4. **Not right after a rollback.** A `RollbackWorld` restore empties the stores, and the server
   does not send the entities again: "never received" checked just after a restore holds for the
   wrong reason. Capture the baseline after the restore, or `Clear()` and provoke a fresh send.

The engine E2E suite exercises exactly this shape with a creature that spawns out of range. The
whole scenario, usings included (`BlockPos.Offset(int, int, int)` is
`Atlas.Api.BlockPosExtensions.Offset`: the engine's own `BlockPos.Offset` takes a `BlockFacing`, so
`using Atlas.Api;` is needed):

```csharp
using System.Threading.Tasks;
using Atlas.Api;                          // BlockPos.Offset(int, int, int), ITestPlayer
using Atlas.XUnit;
using Vintagestory.API.Common.Entities;   // Entity
using Vintagestory.API.MathTools;         // BlockPos
using Xunit;

public class EntityAbsenceScenarios : AtlasScenarioBase
{
    [AtlasScenario]
    public async Task Observer_Should_NotReceiveAChicken_UntilItGoesIntoRange()
    {
        ITestPlayer observer  = await World.JoinPlayer("Observer");
        ITestPlayer neighbour = await World.JoinPlayer("Neighbour");

        // The neighbour goes far away and a chicken spawns next to him, out of the observer's range.
        BlockPos far = World.Spawn.Offset(700, 0, 0);
        await neighbour.TeleportTo(far);
        Entity chicken = World.SpawnEntity("game:chicken-rooster", far.Offset(2, 1, 2));

        // The control, first: the neighbour is in range, so the chicken must reach him. This proves
        // the machinery was listening the whole time.
        await World.Until(() => neighbour.Client.HasReceivedEntity(chicken.EntityId));

        await World.Ticks(60);                  // a generous window, not a bound: the slowest arrival seen is 38 passes
        Assert.False(observer.Client.HasReceivedEntity(chicken.EntityId));

        // The condition lifts: the observer goes into range, and the same entity must now arrive.
        await observer.TeleportTo(far.Offset(-2, 0, -2));
        await World.Until(() => observer.Client.HasReceivedEntity(chicken.EntityId));
    }
}
```

For a hidden player the shape is the same: he must be hidden before anything could have reached
the observer (join the observer first, hide the player, then bring him into range), the wait is
generous, and the check that he arrives once the mod shows him again is the control.

The same shape serves the player-groups listing: `GroupListings()` always has a first, empty
entry from the join to use as the control, `GroupUpdates()` shows a group being added, and the
next `GroupListings()` entry is what proves a group was dropped (a client replaces its groups
with a listing and only adds or replaces on an update).

## Which entities a client still knows

An arrival says an entity reached the client; a hide in the middle of a session, a despawn or a
player leaving range is the server telling the client the entity is gone, and `HasReceivedEntity`
cannot say that: it stays true. Two members answer it, since 0.16.

- `EntityDepartures()` lists every entity of every despawn packet (packet 36), each with the
  `Tick` and `Sequence` of its packet and the engine's reason when the packet has one.
- `KnowsEntity(id)` is the derived answer: the entity arrived, over any path, and the server has
  not told the client it is gone since. It is the client's present state, so unlike every list
  above it belongs to no capture window. `Clear()` and a rollback restore apply the arrivals and
  departures they drop to it and leave it otherwise alone, which is what lets a scenario open a
  window with `Clear()` and still ask "does the client hold him now" (a `HasReceivedEntity` after
  the same `Clear()` says false for an entity the client holds, and an absence assertion on it
  passes for the wrong reason).

```csharp
ITestPlayer observer = await World.JoinPlayer("Observer");
ITestPlayer witness  = await World.JoinPlayer("Witness");
ITestPlayer subject  = await World.JoinPlayer("Subject");
long id = subject.Entity.EntityId;
await World.Until(() => observer.Client.KnowsEntity(id) && witness.Client.KnowsEntity(id));

observer.Client.Clear();                          // a window: KnowsEntity is not reset by it
await subject.ExecuteCommand("/vanish on");       // stands for whatever your mod does to hide him

await World.Until(() => !observer.Client.KnowsEntity(id));
Assert.Contains(observer.Client.EntityDepartures(), d => d.EntityId == id);
Assert.True(witness.Client.KnowsEntity(id));      // the control: only the observer lost him
```

What the engine does, measured on 1.21.7 and 1.22.3 and read in the decompiled engine, and what
it means for a scenario:

- **On the engine's despawn path, a despawn is reported by two senders, so do not count records
  and do not assert on the reason.** The despawn queue reports it to every client that tracks the
  entity 1 to 4 passes after, with the entity's own reason (`Death` when it has none, so a despawn asked for with
  another reason reads `Death`), then the tracking pass reports it again as `OutOfRange` up to 7
  passes after, because the despawned id is still in the client's tracked set. Sometimes only the
  second one arrives, and on 1.21.7 a probe of four despawns in one pass got only the first.
  Assert on the entity and on `KnowsEntity`.
- **What the two senders put on the wire (packet 36).** The engine flushes the despawn queue in
  its 100 ms update whenever it holds something, and every connected client then gets one
  packet: the queued entities that client tracks. So the packet has no ids (6 bytes, and no
  record) for a client that tracked none of them, and 6 bytes of header plus 6 per entity id for
  one that did: 12 bytes for one entity, 30 for four, measured on 1.21.7 and 1.22.3 (an id is a
  varint, so a large one costs more). Despawns of the same flush share the packet. On 1.22 the
  flush is held back, for up to 15 of those updates (1.5 s), while a batch of entity spawns is still
  being sent, so wait for the packet and not for a fixed number of ticks (read in the decompiled
  1.22.3, 1.22.4 and 1.22.7; 1.21.7 has no hold-back). The tracking
  pass sends a client that tracked the entity a packet of its own for the ids it no longer
  finds in range, never empty. So one despawn pass parks, for a client that tracked the entity,
  usually two packets with its id (12 bytes each for one entity), and for a client that did
  not, one empty 6-byte packet. A despawn anywhere in the world flushes a packet to every
  client, so a client that tracked the entity can also be sent an empty packet for a despawn it
  did not track (a 1.21.7 probe saw one next to the 30 bytes of four hens).
- **An entity that moves out of the client's range** (a player teleported far away) is reported
  as `OutOfRange` in the same pass.
- **A client that moves away from an entity is not told it is gone,** from about 150 blocks on
  (reported at 140 blocks, not at 170 and beyond): the server unloads that client's chunks with a
  packet Atlas does not decode, and a real client drops the entities in them. `KnowsEntity` keeps
  answering true for them. Move the entity, not the observer, when a scenario needs a departure.
- **A dimension change alone is not a departure:** the engine tracks entities by their
  coordinates, whatever their dimension. A transit that also moves the entity far away is one.
  Manifold's suite saw a witness receive a departure with the reason `OutOfRange` when a player
  walked into a dimension whose arrival point is hundreds of thousands of blocks from where she
  stood, then a new arrival when she came back: the client is told about the jump in coordinates,
  not about the dimension.
- **A player who disconnects** departs for the clients that track his entity, and every client
  also gets the `PlayerData()` departure, which says the player left, not that an entity is gone.
- **A fork that hides an entity from one client** (Stratum's `/vanish`) sends its own packet 36,
  and that packet is the whole departure. Stratum builds the despawn itself: one packet lists the
  entities hidden in that pass, with the reason `Unload` (not `Death`, not `OutOfRange`), and it
  is stamped at the tick the command returns, so `KnowsEntity` is already false at the first poll
  of a `World.Until`. The entity has not despawned on the server, so the engine's despawn queue is
  not involved, and the fork takes the id out of the client's tracked set, so the tracking pass
  has nothing left to report. The second packet with the reason `OutOfRange` belongs to the
  engine's despawn path only: after a Stratum hide none followed within 60 passes. Expect one
  record per hidden entity and the fork's reason, and assert on the entity and on `KnowsEntity`
  as above. That is how a hide in the middle of a session becomes assertable. A hide that
  happened before the observer ever saw the entity is an absence of arrivals, not a departure:
  use the absence recipe above.
- **After a `RollbackWorld` restore** the stores are empty, then the server despawns what the
  restore removed, a few passes later: a departure with no arrival to pair it with. Do not pair
  them; ask `KnowsEntity`. The same "never received" caveat as for arrivals applies right after the
  restore.
- An absence of departures needs a window and a positive control like an absence of arrivals: a
  departure is not instantaneous, and the empty packet a client that tracked nothing gets (above)
  produces no record, so a packet of kind 36 in `UnreadPackets` is not a departure.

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
a window calls `Clear()` first, acts, then reads. `KnowsEntity` is the one answer that does not
start over with the window. The join itself sends chat lines (the welcome
notification, join announcements), so the first read after `JoinPlayer` already has them.

**`SaveNow()` announces itself in the chat.** The engine broadcasts "Saving game world...." to
every joined player when a save runs, `World.SaveNow()` included, so the line is in
`ChatLines()` afterwards. A scenario that asserts on a player's chat around a save calls
`Clear()` right before it, or counts the line as part of what the player saw.

**The drain is exclusive: a side reader of the receive buffer sees nothing.** Since 0.16 a
tick listener per test player empties the connection's receive buffer
(`DummyTcpNetClient.ReadMessage()`) on every server pass, whether or not a scenario reads
`player.Client`, and it is the only consumer. A helper that peeks at that buffer by reflection
finds it empty every time, so an assertion there that a packet is absent passes for the wrong
reason, and its positive control, a case where the packet is known to arrive, fails at once.
That is on purpose: before 0.16 the same helper saw packets only until a `Client` read came
first, and a position or count it saved before that read was stale afterwards, so the same
assertion passed or failed depending on the order of two reads. Move such a helper to the
observations: `EntityArrivals()`, `EntityDepartures()` and `KnowsEntity` for entities,
`PlayerData()`, `GroupListings()` and `GroupUpdates()` for the player and group packets, `Chat()`
and `Packets<T>` for the rest. Every packet kind they do not cover is dropped as it arrives,
without being decoded.

**A packet that fails to decode is reported once, and the ones behind it survive.** Packets are
decoded when a scenario reads. If one cannot be decoded, the read throws a single
`InvalidOperationException` naming the packet id, its `Tick` and its `Sequence`, with the
original exception inside, after decoding everything else. The failed packet is dropped, so the
next read succeeds.

**`MeasureTicks` includes the drain.** The listener runs inside the server pass, so it is inside
a `MeasureTicks` window and is not excluded. Measured on 1.21.7 and 1.22.3 with three players, the
per-pass listener costs about 1 microsecond and allocates under 0.25 KB per pass, below the
millisecond resolution of `BusyTime`, with no change in its median, its p95 or `AllocatedBytes`
beyond noise. A `Client` read made inside the window (in an `Until` predicate, say) decodes on the
game thread and counts in `AllocatedBytes`, as it always did.

**A scenario that never reads holds only the kinds Atlas decodes.** Atlas takes each test
player's packets out of the connection's receive buffer on every server pass, whether or not the
scenario reads, and drops at once, without decoding it, every packet of a kind it does not
decode: chunks, entity positions and attributes, the calendar, and the rest of what a client is
sent. The UDP queue that
every test player of a host shares is emptied on every pass too, and nothing in it is
observable. What stays is the decoded kinds, as undecoded bytes until a read or a `Clear()`, with
no cap: highlights, particles, mod-channel packets and chat lines, and the entity (arrivals and
despawns), player-data and group packets. On vanilla most of it is mod-channel packets of the game's own channels
(Atlas keeps every channel, because `Packets<T>` can ask for any registered one), about one per
pass while animated entities are near the player. How much that adds up to depends on how many
entities are near and how many of them animate, and on the mods that send on a channel of their
own, so it is a figure for your scene, not for Atlas. Measured, one player that never reads, 100
hens near the spawn, 1,800 passes (about 60 seconds): 1.22.3 parked 1,643 packets, 44 bytes each,
72 KB a minute of `UnreadBytes`; 1.21.7 parked 1,109 packets, 40 bytes each, 44 KB a minute.
Pulse's scene, 123 entities near and a mod channel of its own, measured 47 bytes per packet and
77 KB a minute on 1.22.7. For scale: a 3,000 pass run with 100 hens held 3.6 MB of TCP messages
and 17.7 MB of UDP packets before Atlas dropped what it does not decode, and 0.5 MB of messages
after, of which 0.28 MB is the join's one-off share, so that 0.5 MB is not a rate.

**The counters read 0 right after `JoinPlayer`.** The join's own packets (the entity list,
player data, the group listing, the welcome line and the engine's mod-channel packets) reach the
player after `JoinPlayer` returns and are parked by the passes that follow: in a world without
mods, 0 packets right after the join and after one tick, then 21 to 22 packets and 264 to 277 KB
at the second tick (1.21.7 and 1.22.3); in Pulse's scene 26 packets and 279 KB one tick after,
one of them a single mod-channel packet of 247 KB. So `Assert.Equal(0, player.Client.UnreadPackets)`
right after the join passes for the wrong reason, and a player that never reads holds about
0.28 MB from its first ticks on. Wait a few ticks and `Clear()` before you open a window.

**`UnreadBytes` is not the memory.** It is the serialized size of the unread packets, nothing
else. Each parked packet also holds the engine's message object and its array header (about 75
bytes, whatever the packet's size) and a 16 byte slot in the list, which doubles at powers of two
and so grows in steps no byte counter shows. Measured on 1.22.3, `Clear()` freed 96 bytes of heap
per packet for 19 byte chat lines, 145 for 69 byte ones and 383 for 311 byte ones (4,000 parked
packets each); Pulse's scene, with 47 byte packets, freed 121 (about 2.6 times the serialized
size, with one player or three, and 0.19 MB a minute where `UnreadBytes` said 77 KB). That is one
scene's ratio and not a promise: it falls as packets grow. When you want to bound the memory,
bound `UnreadPackets`.

A long scenario that never reads should still call `Clear()` from time to time, and can assert
the bound it relies on: `UnreadPackets` and `UnreadBytes` count what the player holds that no
read has decoded (the parked, undecoded packets; the lists a read has already decoded are not
counted), and reading them drains nothing, decodes nothing and allocates nothing. Size the bound
for your scene from a run of your own, and leave room for the join's 0.28 MB:

```csharp
await World.Ticks(1000);                         // nothing reads player.Client in the meantime
// The bound is yours: measure your scene first. The join alone is about 25 packets.
Assert.True(player.Client.UnreadPackets < 2_000, $"{player.Client.UnreadBytes} bytes held");
player.Client.Clear();
Assert.Equal(0, player.Client.UnreadPackets);
```

A fixed `UnreadBytes < 1_000_000` is not a safe example: with Pulse's 77 KB a minute and a join
of 0.28 to 0.36 MB it would hold for about eight minutes.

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
