# 管理指令与 3D 边界预览

所有管理指令位于 `/zonejs` 下，要求权限等级 2 及以上。`<uuid>` 支持 Tab 补全，聊天栏中带下划线的 UUID 可直接点击复制。

## 快速建区流程

```text
/zonejs wand                      # 主手木棍：右键选 pos1，潜行右键选 pos2
/zonejs selection                 # 查看选区尺寸与黄色线框预览
/zonejs create spawn              # 用选区创建持久化区域并点击复制 UUID
/zonejs name <uuid> 出生点
/zonejs tag <uuid> add safe
/zonejs priority <uuid> 50
/zonejs rule <uuid> blockBreak deny
/zonejs rule <uuid> pvp deny
/zonejs show <uuid>
/zonejs debug
/zonejs clear                     # 退出选区模式并清除选区预览
```

## 指令清单

| 子命令 | 用途 |
| --- | --- |
| `help` | 查看指令分类与 UUID 复制说明 |
| `list [页码]` | 列出当前维度全部区域（每页 8 条，按优先级排序） |
| `here [页码]` | 列出执行位置覆盖的区域（含停用区域） |
| `info <uuid>` | 查看边界、形状类型、来源、人数/访客数、状态、寿命、父子关系、跟随目标、标签、定时器与本区规则 |
| `debug [x y z]` | 列出指定方块处每条生效保护规则及其决定区域 |
| `wand` | 切换普通木棍选区模式（不发放或消耗木棍） |
| `pos1 [x y z]` / `pos2 [x y z]` | 指令设置两点坐标（支持相对坐标） |
| `selection` | 显示完整选区尺寸与边界 |
| `create <定义ID>` | 用选区创建持久化区域 |
| `safe <uuid>` | 查询当前已加载范围内的候选安全落点（不传送） |
| `show <uuid>` / `hide` | 预览指定区域或提前关闭预览 |
| `clear` | 清除个人选点、退出木棍模式并关闭预览 |
| `name <uuid> <名称>` | 修改显示名称（支持中文与空格） |
| `tag <uuid> add/remove <标签>` | 增删区域标签（不带 `#`） |
| `priority <uuid> <整数>` | 修改重叠优先级 |
| `active <uuid> true/false` | 设置区域自身开关 |
| `rule <uuid> <规则键> allow/deny/clear` | 允许、拒绝或清除本地保护规则 |
| `resize <uuid> confirm` | 用选区替换边界（保留 UUID、数据与来源） |
| `delete <uuid> confirm` | 永久删除区域（子区域解除关联并保留，世界方块不变） |

## 服务端脚本触发 3D 预览

```js
ZoneEvents.playerEnter('#safe', event => {
    Zones.preview(event.player, event.zone)
})
```

- `Zones.preview(player, zone)`：向指定玩家发送持续 400 玩家刻（约 20 秒）的 3D 线框预览（脚本下发时普通玩家同样可见）。
- `Zones.hidePreview(player)`：立即隐藏玩家当前预览。
- `Zones.getSelection(player)`：读取管理员当前完整选区快照（`minX()`～`maxZ()`），未选完或无权限返回 `null`。
- **线框颜色含义**：黄色 = 选区，青绿色 = 生效中区域，红色 = 未生效区域，紫色 = 组合形状中的差集扣除部分。
