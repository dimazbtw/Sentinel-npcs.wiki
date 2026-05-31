# Commands

Base command: `/npc` (aliases `/snpc`, `/sentinelnpc`). Everything works from the **GUI** (`/npc`)
or **commands**. Commands act on your **selected** NPC.

**Select an NPC:** `/npc select <id>`, **shift-click** it (admins: shift-left selects, shift-right
opens the editor), or `/npc tool` for the selector stick.

| Command | Description |
|---|---|
| `/npc` | Open the main menu |
| `/npc help [page]` | Command overview |
| `/npc tool` | Get the selection stick |
| `/npc select <id>` · `deselect` | Set / clear your selection |
| `/npc create <type> <id>` | Create and select a new NPC |
| `/npc list [page]` · `near [radius]` | List all / nearby NPCs |
| `/npc edit` · `info` · `remove` | Edit GUI / print info / delete |
| `/npc clone <id>` · `rename <id>` | Duplicate / rename |
| `/npc move` · `tp` · `tpcoords <x y z [yaw pitch]>` | Move NPC to you / you to NPC / NPC to coords |
| `/npc set <prop> <value…>` | Common + type-specific properties (see [[NPC Types]]) |
| `/npc action <left\|right\|approach\|leave> …` | Click & proximity actions (see [[Actions]]) |
| `/npc particle <add\|remove\|list\|set>` | See [[Particles]] |
| `/npc hologram <add\|set\|remove\|list\|clear\|offset\|spacing>` | See [[Holograms]] |
| `/npc path …` · `roam …` · `record …` | See [[Movement]] |
| `/npc pose <part> <x y z>` · `equip <slot> [hand\|clear]` | Armor Stand pose / equipment |
| `/npc reload` | Reload config + NPCs |

`<type>`: `player`, `entity`, `armor_stand`, `floating_head`, `item_display`, `model_engine`. Every
level has tab-completion.

## Permissions

| Node | Grants |
|---|---|
| `sentinelnpcs.command.create` / `.remove` / `.edit` / `.list` / `.reload` | The matching command |
| `sentinelnpcs.*` | All of the above (default: `op`) |

All nodes default to `op`. The selection stick and every mutation command require `.edit`.