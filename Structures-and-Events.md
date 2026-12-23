# Structures and zone events

## Bind a template

Save in `kubejs/startup_scripts` and restart.

```js
ZoneEvents.definitions(event => {
    event.create('igloo_room')
        .templateFile('minecraft:igloo/top.nbt')
        .localBox(1, 1, 2, 3, 3, 5)
        .tag('dungeon')
        .priority(50)
})
```

Omit `localBox(x1,y1,z1,x2,y2,z2)` for the whole template. The box rotates and mirrors with placement. Give each room a separate definition ID.

| Source | Scope | Deduplication |
| --- | --- | --- |
| `structure(id)` | World generation, `/place structure` | Start chunk |
| `template(id)`, `templateFile(file)` | Named templates, structure blocks, `/place template` | Whole bounds or local transform |
| `jigsaw(poolId)` | Jigsaw pool | Origin |
| `feature(id)` | `/place feature` | Target block |

Use `templateFile('minecraft:igloo/top.nbt')` across versions. For file paths, use the directory names below.

| Version | Data pack | World save |
| --- | --- | --- |
| 26.1.2 | `data/<ns>/structure/a.nbt` | `generated/<ns>/structure/a.nbt` |
| 1.21.1 | `data/<ns>/structure/a.nbt` | `generated/<ns>/structures/a.nbt` |
| 1.20.1 | `data/<ns>/structures/a.nbt` | `generated/<ns>/structures/a.nbt` |

- Use `bounds('structure')` for the whole structure or `bounds('pieces')` and `piece(id)` for structure or jigsaw pieces. Options include `expand(x,y,z)`, `dimension(id)`, `name(text)`, `persistent(false)`, `expireAfter(ticks)` and protection rules.
- Structure blocks embed fully enclosed persistent zones by default. Opt out with `zone.setTemplateExport(false)`. Check custom NBT before sharing. Player records and personal trust stay private.
- Placement restores shapes, hierarchy, tags, rules and data. Embedded and scripted zones spawn independently. New instances fire `created` then `structureGenerated`.

## Server events

Use `kubejs/server_scripts`. Except for `structureGenerated`, handlers accept a definition ID, a `#tag` or no filter.

```js
ZoneEvents.structureGenerated(event => {
    const zone = event.zone
    console.info(zone.getSourceType() + ' ' + zone.getSourceId())
})

ZoneEvents.zoneCollisionStart('igloo_room', event => {
    if (event.otherZone.hasTag('danger')) event.zone.increment('alerts', 1)
})
```

Sources include `manual`, `structure`, `template`, `embedded`, `jigsaw` and `feature`. Read the deduplication key with `getSourceAnchor()` and piece bounds with `getPieces()`.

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
| `changed` | Name, priority, tags, bounds, rules, parent, follow target, or `templateExport` modified |
| `zoneCollisionStart` / `zoneCollisionEnd` | Active zones start or stop sharing blocks, including deactivation and removal |
| `timer` / `expired` | Timer and expiry |
| [Cancelable events](Protection-and-Dynamics) | `beforePlayerEnter`, `beforePlayerLeave`, `blockBreak`, `blockPlace`, `blockInteract`, `entityInteract` |

Collisions are sampled at the end of each level tick, including existing overlaps on the first sample. Each pair fires once per side. Global handlers receive both directions. Inspect `event.zone`, `event.otherZone` and the reason (`overlap` or `separated`).

Depending on the event, read `event.level`, `zone`, `player`, `entity`, `playerCount`, `stayTicks` and `reason`. Check visits with `zone.isDiscovered()`, `hasVisited(playerOrUuid)` and `getVisitorCount()`.
