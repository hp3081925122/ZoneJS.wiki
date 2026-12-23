# ZoneJS 中文文档

**ZoneJS（区域 JS）** 是一款面向 KubeJS 的全功能三维区域系统附属模组，覆盖区域持久化、分层空间索引、组合几何形状、结构自动建区、进出与探索事件、保护规则、父子层级、动态跟随、定时任务与游戏内 3D 线框预览。

- **Minecraft 1.21.1 · NeoForge · KubeJS 7 · Java 21**
- 全局对象 `Zones` 在 `kubejs/server_scripts` 中注册；结构自动建区定义 `ZoneEvents.definitions` 放在 `kubejs/startup_scripts`，其余运行时事件均在 `kubejs/server_scripts` 中注册。
- 区域按维度持久化至 `data/zonejs_zones.dat`，通过分层空间索引查询，无需加载覆盖范围内的区块。

[English Documentation](Home)

## 目录

- [[核心查询与组合形状|Core-and-Shapes-zh]] — `Zones` 查询与创建、区域/玩家 NBT、球体/圆柱/凹多边形与并集/差集组合、`randomPos`/`randomSafePos`
- [[结构自动建区与事件|Structures-and-Events-zh]] — 结构/部件/模板/拼图/地物自动建区（`ZoneEvents.definitions`）及 20+ 进出、探索与生命周期事件
- [[保护规则、跟随与定时任务|Protection-and-Dynamics-zh]] — 13 项保护规则、`itemRule` 物品例外、豁免与 `zonejs_bypass`、可取消进出事件、父子关系、实体跟随、临时区域与定时器
- [[管理指令与 3D 预览|Commands-and-Preview-zh]] — `/zonejs` 管理指令、木棍选区与客户端 3D 边界线框预览
