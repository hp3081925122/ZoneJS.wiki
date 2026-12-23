# 结构与区域事件

## 绑定模板

放入 `kubejs/startup_scripts`，修改后完整重启。

```js
ZoneEvents.definitions(event => {
    event.create('igloo_room')
        .templateFile('minecraft:igloo/top.nbt')
        .localBox(1, 1, 2, 3, 3, 5)
        .tag('dungeon')
        .priority(50)
})
```

省略 `localBox(x1,y1,z1,x2,y2,z2)` 覆盖整份模板。局部框随模板旋转、镜像。多个房间用不同定义 ID。

| 来源 | 范围 | 去重依据 |
| --- | --- | --- |
| `structure(id)` | 自然生成、`/place structure` | 起始区块 |
| `template(id)`、`templateFile(file)` | 具名模板、结构方块、`/place template` | 完整外框或局部变换 |
| `jigsaw(poolId)` | 拼图池 | 起点 |
| `feature(id)` | `/place feature` | 目标方块 |

跨版本脚本可直接用 `templateFile('minecraft:igloo/top.nbt')`。按文件路径填写时，目录名随版本变化。

| 版本 | 数据包 | 世界存档 |
| --- | --- | --- |
| 26.1.2 | `data/<ns>/structure/a.nbt` | `generated/<ns>/structure/a.nbt` |
| 1.21.1 | `data/<ns>/structure/a.nbt` | `generated/<ns>/structures/a.nbt` |
| 1.20.1 | `data/<ns>/structures/a.nbt` | `generated/<ns>/structures/a.nbt` |

- `bounds('structure')` 取整体，`bounds('pieces')` 与 `piece(id)` 选结构或拼图部件。支持 `expand(x,y,z)`、`dimension(id)`、`name(text)`、`persistent(false)`、`expireAfter(ticks)` 和保护规则。
- 结构方块默认内嵌完整落在范围内的持久区域。用 `zone.setTemplateExport(false)` 排除。分享前检查自定义 NBT，个人信任和玩家记录不会导出。
- 放置时还原形状、层级、标签、规则和数据。内嵌与脚本定义独立建区。新实例依次触发 `created` 和 `structureGenerated`。

## 服务端事件

放入 `kubejs/server_scripts`。除 `structureGenerated` 外，支持全局、定义 ID 和 `#标签` 筛选。

```js
ZoneEvents.structureGenerated(event => {
    const zone = event.zone
    console.info(zone.getSourceType() + ' ' + zone.getSourceId())
})

ZoneEvents.zoneCollisionStart('igloo_room', event => {
    if (event.otherZone.hasTag('danger')) event.zone.increment('alerts', 1)
})
```

来源类型有 `manual`、`structure`、`template`、`embedded`、`jigsaw`、`feature`。用 `getSourceAnchor()` 读去重标识，`getPieces()` 读部件。

| 事件 | 触发条件 |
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
| `changed` | 修改名称、优先级、标签、边界、规则、父级、跟随目标或 `templateExport` |
| `zoneCollisionStart` / `zoneCollisionEnd` | 两个生效区域开始或停止共用方块，含停用和删除 |
| `timer` / `expired` | 定时与到期 |
| [进出和交互拦截](Protection-and-Dynamics-zh) | `beforePlayerEnter`、`beforePlayerLeave`、`blockBreak`、`blockPlace`、`blockInteract`、`entityInteract` |

碰撞在维度刻末采样。首次监听时已有的相交也会触发。每对按双方各发一次，全局监听会收到两次。用 `event.zone` 和 `event.otherZone` 区分，原因分别为 `overlap` 和 `separated`。

按事件读取 `event.level`、`zone`、`player`、`entity`、`playerCount`、`stayTicks` 和 `reason`。探索查询用 `zone.isDiscovered()`、`hasVisited(playerOrUuid)`、`getVisitorCount()`。
