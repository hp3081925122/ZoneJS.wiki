# Admin Commands & 3D Wireframe Preview

All commands live under `/zonejs` and require permission level 2+. `<uuid>` supports Tab completion and click-to-copy from chat output.

## Quick Workflow

```text
/zonejs wand                      # Right-click block = pos1, Sneak+Right-click = pos2 (with a normal stick)
/zonejs selection                 # Inspect selection dimensions & yellow wireframe
/zonejs create spawn              # Create persistent zone and copy returned UUID
/zonejs name <uuid> Spawn Hub
/zonejs tag <uuid> add safe
/zonejs priority <uuid> 50
/zonejs rule <uuid> blockBreak deny
/zonejs rule <uuid> pvp deny
/zonejs show <uuid>
/zonejs debug
/zonejs clear                     # Exit wand mode & clear selection preview
```

## Full Subcommand Reference

| Subcommand | Purpose |
| --- | --- |
| `help` | Command overview & UUID copy help |
| `list [page]` | List all zones in the current dimension (8 per page, priority-sorted) |
| `here [page]` | List all zones covering the execution position (including inactive) |
| `info <uuid>` | Show bounds, shape type, source, player/visitor counts, state, expiry, hierarchy, follow target, tags, timers & local rules |
| `debug [x y z]` | Explain every effective protection rule and which zone decides it at a block |
| `wand` | Toggle stick selection mode (does not give or consume a stick) |
| `pos1 [x y z]` / `pos2 [x y z]` | Set selection corners by command (supports relative coordinates) |
| `selection` | Show current selection dimensions & bounds |
| `create <id>` | Create a persistent zone from current selection |
| `safe <uuid>` | Query a candidate safe standing position inside loaded chunks |
| `show <uuid>` / `hide` | Show or hide 3D wireframe preview for a zone |
| `clear` | Clear personal selection, wand mode, and preview |
| `name <uuid> <name>` | Set display name (supports spaces & Unicode) |
| `tag <uuid> add/remove <tag>` | Add or remove a zone tag |
| `priority <uuid> <int>` | Change overlap priority |
| `active <uuid> true/false` | Toggle zone enabled state |
| `rule <uuid> <key> allow/deny/clear` | Allow, deny, or clear a local protection rule |
| `resize <uuid> confirm` | Replace zone bounds with current selection (keeps UUID, data & source) |
| `delete <uuid> confirm` | Permanently delete zone (detaches children, leaves world blocks untouched) |

## Script-Driven 3D Boundary Preview

```js
ZoneEvents.playerEnter('#safe', event => {
    Zones.preview(event.player, event.zone)
})
```

- `Zones.preview(player, zone)` — Sends a 3D wireframe preview lasting 400 player ticks (~20s) to the player (works for non-op players when triggered by scripts).
- `Zones.hidePreview(player)` — Immediately hides the player's current preview.
- `Zones.getSelection(player)` — Returns the admin's current selection snapshot (`minX()`..`maxZ()`), or `null`.
- **Wireframe Colors**: Yellow = selection, Cyan-green = active zone, Red = inactive zone, Purple = subtracted CSG shapes.
