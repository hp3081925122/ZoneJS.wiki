# Core Zones, Spatial Queries & Composite Shapes

## Quick Start (`kubejs/server_scripts/zones.js`)

```js
ServerEvents.loaded(event => {
    const level = event.server.overworld()
    const hall = Zones.getOrCreate(level, 'castle', -32, 50, -32, 31, 90, 31)
    hall.addTag('dungeon').setPriority(10)
})
```

## Queries & Creation (`Zones`)

All coordinates are inclusive integer block coordinates. Opposite corners may be passed in any order. Passing an `entity` evaluates its foot block.

| Call | Description |
| --- | --- |
| `Zones.create(level, id, x, y, z, x2, y2, z2)` | Creates a new persistent box zone with a fresh UUID |
| `Zones.create(level, id, shape)` | Creates a new persistent zone using any `ZoneShape` |
| `Zones.getOrCreate(level, id, x, y, z, x2, y2, z2)` | Finds an existing manual zone matching dimension, ID & bounds, or creates one |
| `Zones.getByUUID(level, uuid)` | Returns the zone instance or `null` |
| `Zones.byId(level, id)` / `Zones.byName(level, name)` / `Zones.byTag(level, tag)` | Exact-match lists (tags without `#`) |
| `Zones.byStructure(level, structureId)` | All zones generated from that structure ID |
| `Zones.byTemplate(level, templateId)` / `Zones.byTemplateFile(level, file)` | All zones generated from that template ID or `.nbt` path (both `template` & `embedded`) |
| `Zones.copy(level, zonesList, dx, dy, dz)` | Clones a list of zones translated by `(dx, dy, dz)`, preserving relative parent-child links |
| `Zones.count(level)` / `Zones.all(level)` | Total zone count or all zone instances in a dimension |
| `Zones.at(entity)` / `Zones.at(level, x, y, z)` | All zones covering that position |
| `Zones.primary(entity)` | Highest-priority active zone at the entity, or `null` |
| `Zones.intersecting(level, x, y, z, x2, y2, z2)` | All zones sharing at least one block with the box |
| `Zones.within(entity, radius)` / `Zones.within(level, x, y, z, radius)` | Zones whose closest block is within 3D Euclidean `radius` |
| `Zones.nearest(entity)` / `Zones.nearest(entity, selector)` / `Zones.nearest(level, x, y, z, selector)` | Closest zone or `null` (`selector`: definition ID, `#tag`, or `""`) |

Results are ordered by priority descending, creation tick ascending, then UUID lexicographically.

## Query and copy · 0.10.0

```js
const rooms = Zones.byTemplate(level, 'minecraft:igloo/top')
const copies = Zones.copy(level, rooms, 32, 0, 0)
```

Use a server callback with a `level`. Each call creates zones and leaves blocks in place. Use `zone.copyBy(dx, dy, dz)` for one zone.

- Copies keep input order, skip duplicates and preserve in-batch parents, shapes, general rules, independent NBT, remaining lifetime and export settings. Each gets a fresh UUID, source `manual` and a `created` event with reason `copy`.
- Copies omit player data, visits, personal trust, following and timers. A missing parent leaves its child unattached.
- `getEntities()` and `getEntityCount()` check loaded non-player entities by foot position without event listeners. Avoid large queries every tick.

## Zone Instance API

`setActive(bool)` changes the local switch. `isEnabled()` reads it. `isActive()` also checks ancestors and follow targets.

- **Metadata**: `getId()`, `getUuid()`, `getDimension()`, `getCreatedTime()`, `getName()`, `setName(name)`, `getPriority()`, `setPriority(value)`
- **Tags**: `getTags()`, `addTag(tag)`, `removeTag(tag)`, `hasTag(tag)` (case-sensitive)
- **Bounds & Spatial**: `getMin()`, `getMax()`, `getCenter()`, `getBounds()`, `setBounds(x, y, z, x2, y2, z2)`, `contains(entity)`, `contains(x, y, z)`, `intersects(otherZone)`, `distanceTo(x, y, z)`, `copyBy(dx, dy, dz)`
- **Entities**: `getPlayers()`, `getPlayerCount()`, `getEntities()`, `getEntityCount()` *(non-player entities currently inside the exact shape, works even without enter/leave listeners)*
- **World upgrades** — 26.1.2 stores zones in `data/zonejs/zones.dat` per dimension. Back up first. ZoneJS does not import the old `data/zonejs_zones.dat` automatically.
- **Persistent NBT**: `getPersistentData()`, `getPlayerData(player)`, `playerData(uuidString)`, `getInt(key)`, `increment(key, delta)`
- **Lifecycle & Template Export**: `remove()`, `isRemoved()`, `isPersistent()`, `isTemplateExportEnabled()`, `setTemplateExport(bool)` *(default `true` for persistent zones)*

---

## Composite 3D Shapes & Boolean CSG

```js
ServerEvents.loaded(event => {
    const level = event.server.overworld()
    if (!Zones.byId(level, 'ring_arena').isEmpty()) return
    const ring = Zones.cylinder(0, 0, 24, 60, 88)
        .subtract(Zones.cylinder(0, 0, 8, 60, 88))
    Zones.create(level, 'ring_arena', ring).addTag('arena')
})
```

| Method | Meaning |
| --- | --- |
| `Zones.box(x1, y1, z1, x2, y2, z2)` | Axis-aligned box shape |
| `Zones.sphere(x, y, z, radius)` | 3D Euclidean sphere (radius `0` = center block only) |
| `Zones.cylinder(x, z, radius, minY, maxY)` | Vertical cylinder centered at `(x, z)` |
| `Zones.polygon(minY, maxY, [x1, z1, ...])` | Extruded simple polygon (3–256 vertices, supports concave polygons. no duplicate start/end or self-intersection) |
| `shape.union(other)` / `shape.subtract(other)` | Boolean union / difference (rejects empty results. max tree depth 24, max 8191 nodes) |
| `shape.contains(x, y, z)` / `shape.intersects(other)` | Exact shape containment / intersection |
| `shape.getType()` / `shape.getBounds()` | Shape type & outer bounding box |
| `zone.getShape()` / `zone.getShapeType()` / `zone.setShape(shape)` | Inspect or replace a zone's shape while keeping UUID, rules & NBT |

## Random & Safe Standing Positions

```js
ZoneEvents.playerFirstEnter('ring_arena', event => {
    const pos = event.zone.randomSafePos(48)
    if (pos != null) {
        event.player.tell('Safe spot: ' + pos.getX() + ', ' + pos.getY() + ', ' + pos.getZ())
    }
})
```

- `zone.randomPos(attempts?)` — Picks a random block inside the shape without collision/chunk checks (default 32 attempts, range 1–128).
- `zone.randomSafePos(attempts?)` — Finds a candidate standing foot block inside loaded chunks (solid support below, air at feet & head, collision/world-border/height/fluid/magma hazard checks). Returns `null` if none found.
