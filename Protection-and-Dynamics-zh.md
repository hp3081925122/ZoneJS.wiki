# 保护规则、父子层级、跟随与定时任务

## 13 项区域保护规则

规则可在启动期结构定义（`ZoneEvents.definitions`）或运行期实例（`zone.rule(key, bool)` / 快捷方法 `.allowXxx(bool)`）上设置。未设置时自动回退至低优先级重叠区域。

| 规则键 | 快捷方法 | 传入 `false` 时的效果 |
| --- | --- | --- |
| `pvp` | `allowPVP` | 攻击者或受害者所在区域禁 PVP 时阻止玩家互伤（含间接玩家伤害） |
| `damage` | `allowDamage` | 按受伤者位置取消生物与玩家的全部伤害 |
| `blockBreak` | `allowBlockBreak` | 禁止玩家破坏方块 |
| `blockPlace` | `allowBlockPlace` | 禁止放置方块（多方块任一格受限即取消整次放置） |
| `blockInteract` | `allowBlockInteract` | 禁止右键交互方块 |
| `entityInteract` | `allowEntityInteract` | 禁止右键交互区内实体 |
| `explosion` | `allowExplosion` | 从爆炸影响列表中排除区内方块与实体 |
| `mobSpawn` | `allowMobSpawn` | 拒绝服务端主线程生物生成位置检查 |
| `itemUse` | `allowItemUse` | 禁止区内使用手持物品 |
| `itemPickup` | `allowItemPickup` | 禁止区内玩家拾取掉落物 |
| `enter` | `allowEnter` | 禁止玩家从外部进入 |
| `exit` | `allowExit` | 禁止玩家从内部离开 |
| `teleport` | `allowTeleport` | 起点或终点禁传即拒绝传送 |

### 单件物品例外、豁免与脱困机制
- `zone.itemRule(itemId, allow)` / `clearItemRule(itemId)`：为特定物品 ID 覆写本区 `itemUse`。
- `zone.getRule(key)` / `clearRule(key)`：读取或清除本地规则。
- `Zones.allows(level, x, y, z, key)` / `Zones.allows(player, key)`：查询单点最终仲裁结果。
- `zone.trust(uuid)` / `untrust(uuid)` 与 `zone.bypassTag('builder')` / `removeBypassTag('builder')`：按玩家 UUID 或原版 `/tag` 豁免。
- **紧急脱困**：管理员执行 `/tag <玩家名> add zonejs_bypass` 可跳过所有区域限制与前置进出拦截。

### 可取消的玩家进出与交互事件（`server_scripts`）

在 26.1.2 中，把下方的 `event.player.getTags()` 换成 `event.player.entityTags()`。区域标签仍用 `zone.getTags()`。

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

- 进出前置事件（`beforePlayerEnter`、`beforePlayerLeave`）：`event.level`、`event.destinationLevel`、`event.destination`、`event.reason`（`'move'` 或 `'teleport'`）。

| 事件 | 目标位置 `event.pos` 对应的字段 |
| --- | --- |
| `blockBreak` | `blockState`、`hand`、`item` |
| `blockPlace` | `blockState`。多方块逐格触发，取消一格会撤销整次放置 |
| `blockInteract` | `blockState`、`hand`、`item`。空手也触发 |
| `entityInteract` | `target`、`hand`、`item`。精确交互和普通交互可能先后触发 |

静态规则先判定。按目标所在区域的优先级派发，跳过停用区域和豁免玩家。用 `event.cancel()` 阻止操作。

---

## 父子区域层级

```js
gate.setParent(hall).setPriority(20)
```

- `setParent(zone)`、`detachParent()`、`getParent()`、`getRoot()`、`getChildren()`、`getDescendants()`。
- 父区域停用会暂停全部后代生效（`reason == 'parent'`）；删除父区域仅解除关联，保留子区域数据。

## 平移与实体跟随

| 方法 | 行为 |
| --- | --- |
| `zone.moveBy(dx, dy, dz)` | 整体相对平移（含部件并集与组合形状） |
| `zone.moveTo(x, y, z)` | 移动中心至指定方块 |
| `zone.follow(entity, dx?, dy?, dz?)` | 绑定同维度实体实时跟随 |
| `zone.stopFollowing()` | 解除跟随并保留当前边界 |
| `zone.isFollowing()` / `getFollowTargetUuid()` / `isWaitingForTarget()` | 查询跟随状态 |

目标离线、死亡、卸载或跨维度时区域暂停（`reason == 'targetMissing'`），返回原维度后自动恢复（`reason == 'targetFound'`）。

## 临时区域、寿命与定时任务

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

- `Zones.temporary(level, id, x, y, z, x2, y2, z2, ticks)`：不写入存档的临时区域。
- `zone.expireAfter(ticks)`、`clearExpiry()`、`getRemainingTicks()`。
- `zone.setTimer(id, ticks)`（一次性）、`zone.setInterval(id, ticks)`（周期）、`getTimerIds()`、`getTimerRemaining(id)`、`cancelTimer(id)`。
- `ZoneEvents.timer`（`event.timerId`、`event.interval`）与 `ZoneEvents.expired`（可在回调内调用 `expireAfter` 或 `clearExpiry` 续期/保留）。
