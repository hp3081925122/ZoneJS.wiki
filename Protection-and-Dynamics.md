# Protection Rules, Hierarchy, Entity Following & Timers

## 13 Protection Rules

Rules can be configured on startup definitions (`ZoneEvents.definitions`) or runtime instances (`zone.rule(key, bool)` / shorthand `.allowXxx(bool)`). Unset rules inherit from lower-priority overlapping zones.

| Rule Key | Shorthand | Effect when `false` |
| --- | --- | --- |
| `pvp` | `allowPVP` | Blocks player-vs-player damage (including indirect player damage) when attacker or victim is inside |
| `damage` | `allowDamage` | Cancels all entity/player damage inside the zone |
| `blockBreak` | `allowBlockBreak` | Prevents players from breaking blocks |
| `blockPlace` | `allowBlockPlace` | Prevents block placement (cancels multi-block placement if any block is denied) |
| `blockInteract` | `allowBlockInteract` | Prevents right-clicking blocks |
| `entityInteract` | `allowEntityInteract` | Prevents right-clicking entities inside |
| `explosion` | `allowExplosion` | Excludes blocks & entities inside the zone from explosion damage |
| `mobSpawn` | `allowMobSpawn` | Rejects main-thread mob spawn placement checks inside |
| `itemUse` | `allowItemUse` | Prevents using held items inside |
| `itemPickup` | `allowItemPickup` | Prevents players inside from picking up items |
| `enter` | `allowEnter` | Prevents players from entering from outside |
| `exit` | `allowExit` | Prevents players from leaving from inside |
| `teleport` | `allowTeleport` | Blocks teleportation when origin or destination denies teleport |

### Exceptions, Trust & Emergency Bypass
- `zone.itemRule(itemId, allow)` / `clearItemRule(itemId)` — Overrides `itemUse` for specific item IDs.
- `zone.getRule(key)` / `clearRule(key)` — Inspect or unset a local rule.
- `Zones.allows(level, x, y, z, key)` / `Zones.allows(player, key)` — Query effective rule resolution.
- `zone.trust(uuid)` / `untrust(uuid)` and `zone.bypassTag('builder')` / `removeBypassTag('builder')` — Per-zone exemptions (uses vanilla `/tag`).
- **Emergency Admin Bypass**: `/tag <player> add zonejs_bypass` skips all zone restrictions and cancelable enter/leave hooks for that player.

### Cancelable Movement & Interaction Hooks (`server_scripts`)

On 26.1.2, replace `event.player.getTags()` below with `event.player.entityTags()`. Zone tags still use `zone.getTags()`.

```js
ZoneEvents.beforePlayerEnter('castle', event => {
    if (!event.player.getTags().contains('castle_pass')) event.cancel()
})

ZoneEvents.beforePlayerLeave('#safe', event => {
    if (event.reason == 'teleport') event.cancel()
})

ZoneEvents.blockBreak('#dungeon', event => {
    if (!event.player.getTags().contains('builder')) event.cancel()
})

ZoneEvents.entityInteract('castle', event => {
    if (event.target.type == 'minecraft:villager') event.cancel()
})
```

- Movement hooks (`beforePlayerEnter`, `beforePlayerLeave`): `event.level`, `event.destinationLevel`, `event.destination`, `event.reason` (`'move'` or `'teleport'`).

| Event | Fields at the target position `event.pos` |
| --- | --- |
| `blockBreak` | `blockState`, `hand`, `item` |
| `blockPlace` | `blockState`. Canceling one block cancels the entire placement |
| `blockInteract` | `blockState`, `hand`, `item`. Empty hands also trigger the event |
| `entityInteract` | `target`, `hand`, `item`. Precise and general interactions can fire in sequence |

Static rules run first. Target zones receive events in priority order, skipping inactive zones and exempt players. Use `event.cancel()` to block the action.

---

## Parent-Child Hierarchy

```js
gate.setParent(hall).setPriority(20)
```

- `setParent(zone)`, `detachParent()`, `getParent()`, `getRoot()`, `getChildren()`, `getDescendants()`.
- Deactivating a parent pauses all descendants (`activated`/`deactivated` with `reason == 'parent'`); deleting a parent detaches its children without deleting them.

## Translation & Entity Following

| Method | Behavior |
| --- | --- |
| `zone.moveBy(dx, dy, dz)` | Translates box, structure pieces, or composite shape by offset |
| `zone.moveTo(x, y, z)` | Centers zone at `(x, y, z)` |
| `zone.follow(entity, dx?, dy?, dz?)` | Follows a same-dimension entity each dimension tick |
| `zone.stopFollowing()` | Detaches follow target while keeping last bounds |
| `zone.isFollowing()` / `getFollowTargetUuid()` / `isWaitingForTarget()` | Inspect follow state |

When a followed entity disconnects, dies, unloads, or leaves the dimension, the zone pauses (`reason == 'targetMissing'`) and automatically resumes (`reason == 'targetFound'`) when it returns.

## Temporary Zones, Expiry & Timers

```js
ZoneEvents.playerFirstEnter('castle', event => {
    const p = event.player
    Zones.temporary(event.level, 'welcome_aura',
        p.blockX - 3, p.blockY - 1, p.blockZ - 3,
        p.blockX + 3, p.blockY + 3, p.blockZ + 3, 600)
        .follow(p, 0, 1, 0).allowDamage(false).setTimer('warning', 500)
})

ZoneEvents.timer('welcome_aura', event => {
    if (event.timerId == 'warning') event.zone.increment('warnings', 1)
})
```

- `Zones.temporary(level, id, x, y, z, x2, y2, z2, ticks)` — Non-persistent zone with automatic expiry.
- `zone.expireAfter(ticks)`, `clearExpiry()`, `getRemainingTicks()`.
- `zone.setTimer(id, ticks)` (one-shot), `zone.setInterval(id, ticks)` (repeating), `getTimerIds()`, `getTimerRemaining(id)`, `cancelTimer(id)`.
- `ZoneEvents.timer` (`event.timerId`, `event.interval`) & `ZoneEvents.expired` (call `expireAfter` or `clearExpiry` inside to extend/keep).
