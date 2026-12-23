# 核心查询与组合形状

## 快速上手（`kubejs/server_scripts/zones.js`）

```js
ServerEvents.loaded(event => {
    const level = event.server.overworld()
    const hall = Zones.getOrCreate(level, 'castle', -32, 50, -32, 31, 90, 31)
    hall.addTag('dungeon').setPriority(10)
})
```

## 查询与创建（`Zones`）

坐标均为包含两端的整数方块坐标，两个角点可颠倒。传入实体时按脚下方块判定。

| 调用 | 说明 |
| --- | --- |
| `Zones.create(level, id, x, y, z, x2, y2, z2)` | 新建持久化长方体区域，每次分配新 UUID |
| `Zones.create(level, id, shape)` | 使用任意 `ZoneShape` 创建持久化区域 |
| `Zones.getOrCreate(level, id, x, y, z, x2, y2, z2)` | 按维度、定义 ID 和完整范围匹配手动区域，不存在时创建 |
| `Zones.getByUUID(level, uuid)` | 按 UUID 获取实例，未找到返回 `null` |
| `Zones.byId(level, id)` / `Zones.byName(level, name)` / `Zones.byTag(level, tag)` | 精确匹配列表（标签不带 `#`） |
| `Zones.byStructure(level, structureId)` | 查询指定结构编号自动生成的区域 |
| `Zones.byTemplate(level, templateId)` / `Zones.byTemplateFile(level, file)` | 查询指定模板 ID 或 `.nbt` 路径生成的区域（同时包含 `template` 与 `embedded`） |
| `Zones.copy(level, zonesList, dx, dy, dz)` | 按偏移 `(dx, dy, dz)` 批量复制区域列表，并保留内部父子层级关系 |
| `Zones.count(level)` / `Zones.all(level)` | 维度内区域总数或全部实例列表 |
| `Zones.at(entity)` / `Zones.at(level, x, y, z)` | 覆盖指定位置的所有区域 |
| `Zones.primary(entity)` | 实体位置排在首位的启用区域，没有则返回 `null` |
| `Zones.intersecting(level, x, y, z, x2, y2, z2)` | 与给定长方体至少共用一个方块的区域 |
| `Zones.within(entity, radius)` / `Zones.within(level, x, y, z, radius)` | 到区域最近方块三维直线距离不超过 `radius` 的区域 |
| `Zones.nearest(entity)` / `Zones.nearest(entity, selector)` / `Zones.nearest(level, x, y, z, selector)` | 最近区域或 `null`（支持定义 ID、`#标签` 或空字符串） |

列表默认按优先级降序、创建游戏刻升序、UUID 字典序排列。

## 查询与复制 · 0.10.0

```js
const rooms = Zones.byTemplate(level, 'minecraft:igloo/top')
const copies = Zones.copy(level, rooms, 32, 0, 0)
```

在服务端回调里传入 `level`。每次调用都会创建新区域，只复制区域，不移动方块。单个区域用 `zone.copyBy(dx, dy, dz)`。

- 同维度按输入顺序去重，保留组内父子关系、形状、通用规则、独立 NBT、剩余寿命和导出开关。副本使用新 UUID，来源为 `manual`，触发 `created`，原因是 `copy`。
- 玩家数据、探索、个人信任、跟随和定时任务不复制。只复制子区时会解除原父级。
- `getEntities()` 和 `getEntityCount()` 按脚下方块查询已加载的非玩家实体。无需进出监听，避免每刻大范围查询。

## 区域实例常用方法

`setActive(bool)` 切换自身开关。`isEnabled()` 读自身开关，`isActive()` 还考虑父区和跟随目标。

- **元信息**：`getId()`、`getUuid()`、`getDimension()`、`getCreatedTime()`、`getName()`、`setName(name)`、`getPriority()`、`setPriority(value)`
- **标签**：`getTags()`、`addTag(tag)`、`removeTag(tag)`、`hasTag(tag)`（区分大小写）
- **边界与空间判定**：`getMin()`、`getMax()`、`getCenter()`、`getBounds()`、`setBounds(x, y, z, x2, y2, z2)`、`contains(entity)`、`contains(x, y, z)`、`intersects(otherZone)`、`distanceTo(x, y, z)`、`copyBy(dx, dy, dz)`
- **实体查询**：`getPlayers()`、`getPlayerCount()`、`getEntities()`、`getEntityCount()` *（按精确形状实时查询区域内非玩家实体，无需预先注册进出监听）*
- **存档升级**　26.1.2 按维度保存到 `data/zonejs/zones.dat`。升级前请备份，ZoneJS 不会自动导入旧版 `data/zonejs_zones.dat`。
- **持久化数据**：`getPersistentData()`、`getPlayerData(player)`、`playerData(uuid字符串)`、`getInt(key)`、`increment(key, delta)`
- **删除与模板导出**：`remove()`、`isRemoved()`、`isPersistent()`、`isTemplateExportEnabled()`、`setTemplateExport(bool)` *（持久化区域默认 `true`）*

---

## 几何形状与布尔组合（CSG）

```js
ServerEvents.loaded(event => {
    const level = event.server.overworld()
    if (!Zones.byId(level, 'ring_arena').isEmpty()) return
    const ring = Zones.cylinder(0, 0, 24, 60, 88)
        .subtract(Zones.cylinder(0, 0, 8, 60, 88))
    Zones.create(level, 'ring_arena', ring).addTag('arena')
})
```

| 调用 | 含义 |
| --- | --- |
| `Zones.box(x1, y1, z1, x2, y2, z2)` | 长方体形状 |
| `Zones.sphere(x, y, z, radius)` | 三维球体（半径 0 仅含中心方块） |
| `Zones.cylinder(x, z, radius, minY, maxY)` | 底面为圆的竖直圆柱 |
| `Zones.polygon(minY, maxY, [x1, z1, ...])` | 竖直拉伸多边形（3～256 个顶点，支持凹多边形，不可自交或首尾重复） |
| `shape.union(other)` / `shape.subtract(other)` | 并集 / 差集（结果为空时拒绝创建。形状树最多 24 层、8191 节点） |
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
