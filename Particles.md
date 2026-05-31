# Particles

Each NPC can emit particle effects. Animations are **moving trails** that loop around the NPC.

```
/npc particle add <type>
/npc particle list
/npc particle remove <i>
/npc particle set <i> <field> <value>   # radius, height, count, density, animspeed, trail, spread…
```

Animations: `CIRCLE`, `SPIRAL_UP`, `SPIRAL_DOWN`, `HELIX`, `TORNADO`, `HALO`, `ATOM`, `VORTEX`,
`WINGS`, and `PULSE` (random ambient scatter). The **trail** field controls how much of the path is
drawn at once. Any server particle can be used (the GUI has a searchable picker).