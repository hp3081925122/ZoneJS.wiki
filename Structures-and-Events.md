# Automatic Structure Zones & Runtime Events

## Structure Auto-Zone Definitions (`kubejs/startup_scripts/zone_structures.js`)

```js
ZoneEvents.definitions(event => {
    event.create('ancient_city')
        .structure('minecraft:ancient_city')
        .dimension('minecraft:overworld')
        .bounds('structure')
        .expand(10, 5, 10)
        .name('Ancient City')
        .tag('dungeon')
        .priority(100)
        .persistent(true)

    event.create('village_rooms')
        .structure('minecraft:village_plains')
        .bounds('pieces')
        .piece('minecraft:jigsaw')
        .name('Village Pieces')

    event.create('small_house')
        .template('minecraft:village/plains/houses/plains_small_house_1')
        .name('Small House')
        .priority(120)

    event.create('town_center')
        .jigsaw('minecraft:village/plains/town_centers')
        .bounds('pieces')
        .name('Town Center')

    event.create('oak_site')
        .feature('minecraft:oak')
        .expand(3, 6, 3)
        .name('Oak Site')
})
```

### Source Types & Deduplication

| Method | Scope | Deduplication Key (per dim + def ID + source) |
| --- | --- | --- |
| `structure(id)` | Natural gen, `/place structure`, vanilla piece placement | Structure start chunk `(X, Z)` |
| `template(id)` | `/place template`, Structure Blocks, named templates | Transformed bounding box |
| `jigsaw(poolId)` | `/place jigsaw`, Jigsaw Blocks | Origin block `(X, Y, Z)` |
| `feature(id)` | Successful `/place feature` | Target block `(X, Y, Z)` |

- `bounds('structure')` uses the overall bounding box; `bounds('pieces')` uses the union of piece boxes (gaps excluded).
- `expand(x, y, z)` pads each axis symmetrically (per piece in `pieces` mode).
- `dimension(id)` restricts dimensions; `persistent(false)` makes generated zones non-persistent; `.expireAfter(ticks)` sets initial lifetime.
- Definitions can also attach default protection rules & bypass tags directly (e.g., `.allowPVP(false).allowBlockBreak(false).bypassTag('builder')`).

### `ZoneEvents.structureGenerated` (`server_scripts`)

```js
ZoneEvents.structureGenerated(event => {
    const zone = event.zone
    if (zone.hasTag('dungeon')) {
        zone.getPersistentData().putInt('stage', 1)
    }
    console.info('Zone created ' + zone.getUuid() + ' from ' + zone.getSourceId())
})
```

Source metadata getters on `zone`: `getSourceType()` (`manual`/`structure`/`template`/`jigsaw`/`feature`), `getSourceId()`, `getSourceAnchor()`, `getPieces()`.

---

## Membership, Discovery & Lifecycle Events (`server_scripts`)

All events below support three filter modes: global (no filter), definition ID (`'castle'`), or zone tag (`'#dungeon'`).

```js
ZoneEvents.playerEnter('castle', event => {
    event.player.tell('Entered ' + event.zone.getName() + ' (' + event.playerCount + ' inside)')
})
ZoneEvents.playerFirstEnter('castle', event => {
    event.player.give('minecraft:diamond')
})
ZoneEvents.firstDiscovered('castle', event => {
    event.zone.getPersistentData().putString('discoverer', event.player.getStringUUID())
})
ZoneEvents.playerStay('#dungeon', event => {
    if (event.stayTicks == 200) event.player.tell('You have stayed for 10 seconds!')
})
ZoneEvents.playerLeave('castle', event => {
    console.info('Left castle: reason=' + event.reason + ' ticks=' + event.stayTicks)
})
```

### Event Reference

| Event | Trigger |
| --- | --- |
| `playerEnter` / `playerLeave` | Player enters or leaves a zone instance |
| `entityEnter` / `entityLeave` | Non-player entity enters or leaves (tracked only when listeners exist) |
| `playerStay` / `entityStay` | Fires every 20 consecutive stay ticks inside the zone |
| `playerFirstEnter` | First time this player enters this zone instance |
| `firstDiscovered` | First time any player ever enters this zone instance |
| `occupied` / `empty` | Player count transitions `0 → 1` or `1 → 0` |
| `playerLogin` / `playerLogout` / `playerRespawn` | Player logs in, logs out, or respawns inside the zone |
| `playerDeath` / `entityDeath` | Death event at lowest server priority inside the zone |
| `created` / `removed` | New zone instance created or permanently deleted |
| `loaded` / `unloaded` | Dimension zones restored or dimension unloaded |
| `activated` / `deactivated` | Active state actually changes via `setActive`, parent, or follow target |
| `changed` | Name, priority, tags, bounds, rules, parent, or follow target modified |

### Event Properties & Membership API
- `event.level`, `event.zone`, `event.entity`, `event.player`, `event.playerCount`, `event.stayTicks`, `event.reason` (`position`, `logout`, `death`, `dimension`, `unload`, `discard`, `untracked`, `removed`, `deactivated`, `parent`, `targetMissing`, `targetFound`, `expired`, `name`, `priority`, `tags`, `bounds`, `rules`, `follow`).
- `zone.getPlayers()`, `zone.getPlayerCount()`, `zone.isDiscovered()`, `zone.hasVisited(playerOrUuid)`, `zone.getVisitorCount()`, `zone.setActive(bool)`, `zone.isEnabled()`, `zone.isActive()`.
