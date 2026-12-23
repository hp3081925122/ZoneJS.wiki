# 核心查询与组合形状

## 快速上手（`kubejs/server_scripts/zones.js`）

```js
ServerEvents.loaded(event => {
    const level = event.server.overworld()
    const hall = Zones.getOrCreate(level, 'castle', -32, 50, -32, 31, 90, 31)
    hall.setName('城堡大厅').addTag('dungeon').setPriority(10)

    const gate = Zones.getOrCreate(level, 'gate', -2, 64, -32, 2, 70, -28)
    gate.setName('北门').addTag('entrance').setPriority(20)

    const starts = hall.increment('server_starts', 1)
    const hits = Zones.at(level, 0, 65, -30)
    console.info('ZoneJS starts=' + starts + ' first=' + hits.get(0).getName())
})
```

## 查询与创建（`Zones`）

坐标均为包含两端的整数方块坐标，两个角点可颠倒；传入实体时按脚下方块判定。

| 调用 | 说明 |
| --- | --- |
| `Zones.create(level, id, x, y, z, x2, y2, z2)` | 新建持久化长方体区域，每次分配新 UUID |
| `Zones.create(level, id, shape)` | 使用任意 `ZoneShape` 创建持久化区域 |
| `Zones.getOrCreate(level, id, x, y, z, x2, y2, z2)` | 按维度、定义 ID 和完整范围匹配手动区域，不存在时创建 |
| `Zones.getByUUID(level, uuid)` | 按 UUID 获取实例，未找到返回 `null` |
| `Zones.byId(level, id)` / `Zones.byName(level, name)` / `Zones.byTag(level, tag)` | 精确匹配列表（标签不带 `#`） |
| `Zones.byStructure(level, structureId)` | 查询指定结构编号自动生成的区域 |
| `Zones.count(level)` / `Zones.all(level)` | 维度内区域总数或全部实例列表 |
| `Zones.at(entity)` / `Zones.at(level, x, y, z)` | 覆盖指定位置的所有区域 |
| `Zones.primary(entity)` | 实体位置排在首位的启用区域，没有则返回 `null` |
| `Zones.intersecting(level, x, y, z, x2, y2, z2)` | 与给定长方体至少共用一个方块的区域 |
| `Zones.within(entity, radius)` / `Zones.within(level, x, y, z, radius)` | 到区域最近方块三维直线距离不超过 `radius` 的区域 |
| `Zones.nearest(entity)` / `Zones.nearest(entity, selector)` / `Zones.nearest(level, x, y, z, selector)` | 最近区域或 `null`（支持定义 ID、`#标签` 或空字符串） |

列表默认按优先级降序、创建游戏刻升序、UUID 字典序排列。

## 区域实例常用方法

- **元信息**：`getId()`、`getUuid()`、`getDimension()`、`getCreatedTime()`、`getName()`、`setName(name)`、`getPriority()`、`setPriority(value)`
- **标签**：`getTags()`、`addTag(tag)`、`removeTag(tag)`、`hasTag(tag)`（区分大小写）
- **边界与空间判定**：`getMin()`、`getMax()`、`getCenter()`、`getBounds()`、`setBounds(x, y, z, x2, y2, z2)`、`contains(entity)`、`contains(x, y, z)`、`intersects(otherZone)`、`distanceTo(x, y, z)`
- **持久化数据**：`getPersistentData()`、`getPlayerData(player)`、`playerData(uuid字符串)`、`getInt(key)`、`increment(key, delta)`
- **删除与状态**：`remove()`、`isRemoved()`、`isPersistent()`

---

## 几何形状与布尔组合（CSG）

```js
ServerEvents.loaded(event => {
    const level = event.server.overworld()
    if (!Zones.byId(level, 'ring_arena').isEmpty()) return

    const arena = Zones.cylinder(0, 0, 24, 60, 88)
    const corridor = Zones.polygon(64, 71, [18, -3, 38, -3, 38, 12, 32, 12, 32, 3, 18, 3])
    const hollow = Zones.cylinder(0, 0, 8, 60, 88)

    Zones.create(level, 'ring_arena', arena.union(corridor).subtract(hollow))
        .setName('环形竞技场')
        .addTag('arena')
        .allowBlockBreak(false)
        .allowPVP(true)
})
```

| 调用 | 含义 |
| --- | --- |
| `Zones.box(x1, y1, z1, x2, y2, z2)` | 长方体形状 |
| `Zones.sphere(x, y, z, radius)` | 三维球体（半径 0 仅含中心方块） |
| `Zones.cylinder(x, z, radius, minY, maxY)` | 底面为圆的竖直圆柱 |
| `Zones.polygon(minY, maxY, [x1, z1, ...])` | 竖直拉伸多边形（3～256 个顶点，支持凹多边形，不可自交或首尾重复） |
| `shape.union(other)` / `shape.subtract(other)` | 并集 / 差集（结果为空时拒绝创建；形状树最多 24 层、8191 节点） |
| `shape.contains(x, y, z)` / `shape.intersects(other)` | 精确方块包含与相交判定 |
| `shape.getType()` / `shape.getBounds()` | 读取形状类型与外接包围盒 |
| `zone.getShape()` / `zone.getShapeType()` / `zone.setShape(shape)` | 读取或替换区域形状，保留 UUID、规则与数据 |

## 随机方块与安全落点

```js
ZoneEvents.playerFirstEnter('ring_arena', event => {
    const pos = event.zone.randomSafePos(48)
    if (pos != null) {
        event.player.tell('可站立位置 ' + pos.getX() + ', ' + pos.getY() + ', ' + pos.getZ())
    }
})
```

- `zone.randomPos(attempts?)`：在形状内随机抽取一个方块（不检查区块或碰撞，默认 32 次，可传 1～128）。
- `zone.randomSafePos(attempts?)`：在已加载区块中查找站立玩家候选脚部方块（检查脚下稳固支撑、脚/头空气、碰撞、建筑高度、世界边界及流体/岩浆块等危险），找不到返回 `null`。
