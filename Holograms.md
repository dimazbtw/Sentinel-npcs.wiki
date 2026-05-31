# Holograms

Every NPC can carry a multi-line floating hologram, rendered by the **built-in packet renderer** —
no hologram plugin required.

```
/npc hologram add <text>        # append a line
/npc hologram set <i> <text>    # edit line i
/npc hologram remove <i>        # delete line i
/npc hologram clear             # remove all
/npc hologram offset <y>        # vertical offset
/npc hologram spacing <v>       # gap between lines
```

The packet renderer (`holograms.provider: packet`, default) needs no plugin, resolves
**PlaceholderAPI per viewer**, **follows walking NPCs**, and **works on Folia**. Set
`provider: decentholograms` to use DecentHolograms instead.

Hologram text also supports `&` / hex colors and **ItemsAdder / Nexo** glyph placeholders (e.g.
`:emoji:`) when those plugins are installed.