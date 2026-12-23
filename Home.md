# ZoneJS Wiki

**ZoneJS** is a comprehensive KubeJS addon for creating, querying, protecting, animating, and visualizing persistent 3D zones in Minecraft.

- **Minecraft 1.21.1 · NeoForge · KubeJS 7 · Java 21**
- Global binding `Zones` is available in `kubejs/server_scripts`; `ZoneEvents.definitions` runs in `kubejs/startup_scripts`, and all runtime `ZoneEvents.*` hooks run in `kubejs/server_scripts`.
- Zones are stored per dimension in `data/zonejs_zones.dat` and queried via a hierarchical spatial index without force-loading covered chunks.

[简体中文文档](Home-zh)

## Sections

- [[Core & Composite Shapes|Core-and-Shapes]] — `Zones` queries, persistent & per-player NBT, `box`/`sphere`/`cylinder`/`polygon` shapes, CSG `union`/`subtract`, and `randomPos`/`randomSafePos`
- [[Structures & Events|Structures-and-Events]] — Automatic zones from structures, pieces, templates, jigsaw pools, and features (`ZoneEvents.definitions`), plus 20+ enter/leave/stay/discovery/lifecycle events
- [[Protection & Dynamics|Protection-and-Dynamics]] — 13 priority-resolved protection rules, `itemRule`, trust & bypass (`zonejs_bypass`), cancelable `beforePlayerEnter`/`beforePlayerLeave`, parent-child hierarchy, entity following, temporary zones, expiry & timers
- [[Commands & 3D Preview|Commands-and-Preview]] — `/zonejs` command suite, stick wand selection, and real-time 3D wireframe boundary previews
