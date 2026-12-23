# 结构自动建区与运行时事件

## 结构自动建区定义（`kubejs/startup_scripts/zone_structures.js`）

```js
ZoneEvents.definitions(event => {
    event.create('ancient_city')
        .structure('minecraft:ancient_city')
        .dimension('minecraft:overworld')
        .bounds('structure')
        .expand(10, 5, 10)
        .name('深暗古城')
        .tag('dungeon')
        .priority(100)
        .persistent(true)

    event.create('village_rooms')
        .structure('minecraft:village_plains')
        .bounds('pieces')
        .piece('minecraft:jigsaw')
        .name('平原村庄部件')

    event.create('small_house')
        .template('minecraft:village/plains/houses/plains_small_house_1')
        .name('村庄小屋')
        .priority(120)

    event.create('town_center')
        .jigsaw('minecraft:village/plains/town_centers')
        .bounds('pieces')
        .name('拼图中心')

    event.create('oak_site')
        .feature('minecraft:oak')
        .expand(3, 6, 3)
        .name('橡树周边')
})
```

### 来源类型与去重依据

| 方法 | 覆盖范围 | 同维度/定义 ID/来源下的去重依据 |
| --- | --- | --- |
| `structure(id)` | 自然生成、`/place structure` 及原版结构分区块放置流程 | 结构起始区块 `(X, Z)` |
| `template(id)` | `/place template`、结构方块、具名模板 | 旋转镜像后的完整包围盒 |
| `jigsaw(poolId)` | `/place jigsaw` 与拼图方块 | 起始方块 `(X, Y, Z)` |
| `feature(id)` | 成功执行的 `/place feature` | 目标方块 `(X, Y, Z)` |

- `bounds('structure')` 使用整体包围盒；`bounds('pieces')` 使用部件包围盒并集（空隙不算区域）。
- `expand(x, y, z)` 在各轴对称外扩（部件模式下逐个部件外扩）。
- 支持 `.dimension(id)`、`.persistent(false)`、`.expireAfter(ticks)`，并可直接链式预设保护规则与豁免标签（如 `.allowPVP(false).allowBlockBreak(false).bypassTag('builder')`）。

### `ZoneEvents.structureGenerated`（`server_scripts`）

```js
ZoneEvents.structureGenerated(event => {
    const zone = event.zone
    if (zone.hasTag('dungeon')) {
        zone.getPersistentData().putInt('stage', 1)
    }
    console.info('Zone created ' + zone.getUuid() + ' from ' + zone.getSourceId())
})
```

来源元信息接口：`zone.getSourceType()`（`manual`/`structure`/`template`/`jigsaw`/`feature`）、`getSourceId()`、`getSourceAnchor()`、`getPieces()`。

---

## 进出、探索与生命周期事件（`server_scripts`）

下列全部事件均支持省略筛选（全局）、传入定义 ID（`'castle'`）或传入 `#标签`（`'#dungeon'`）：

```js
ZoneEvents.playerEnter('castle', event => {
    event.player.tell('进入' + event.zone.getName() + '，当前人数 ' + event.playerCount)
})
ZoneEvents.playerFirstEnter('castle', event => {
    event.player.give('minecraft:diamond')
})
ZoneEvents.firstDiscovered('castle', event => {
    event.zone.getPersistentData().putString('discoverer', event.player.getStringUUID())
})
ZoneEvents.playerStay('#dungeon', event => {
    if (event.stayTicks == 200) event.player.tell('你已在这里连续停留 10 秒')
})
ZoneEvents.playerLeave('castle', event => {
    console.info('Castle leave: ' + event.reason + ', ticks=' + event.stayTicks)
})
```

### 事件清单

| 事件 | 触发时机 |
| --- | --- |
| `playerEnter` / `playerLeave` | 玩家进入、离开区域实例 |
| `entityEnter` / `entityLeave` | 非玩家实体进入、离开（仅在注册监听后启用追踪） |
| `playerStay` / `entityStay` | 连续停留每满 20 游戏刻触发 |
| `playerFirstEnter` | 当前玩家首次进入此区域实例 |
| `firstDiscovered` | 此区域首次有任意玩家进入 |
| `occupied` / `empty` | 玩家数从 `0 → 1` 或 `1 → 0` |
| `playerLogin` / `playerLogout` / `playerRespawn` | 玩家在区域内登录、退出、重生 |
| `playerDeath` / `entityDeath` | 玩家或生物在区域内死亡（最低优先级到达时） |
| `created` / `removed` | 新实例创建、永久删除 |
| `loaded` / `unloaded` | 维度存档恢复追踪、维度卸载 |
| `activated` / `deactivated` | 实际生效状态切换（自身开关、父级联动或跟随目标可用性变化） |
| `changed` | 修改名称、优先级、标签、边界、规则、父级或跟随目标 |

### 事件字段与成员查询
- `event.level`、`event.zone`、`event.entity`、`event.player`、`event.playerCount`、`event.stayTicks`、`event.reason`。
- `zone.getPlayers()`、`getPlayerCount()`、`isDiscovered()`、`hasVisited(playerOrUuid)`、`getVisitorCount()`、`setActive(bool)`、`isEnabled()`、`isActive()`。
