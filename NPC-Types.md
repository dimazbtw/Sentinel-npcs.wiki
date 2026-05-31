# NPC Types

Create with `/npc create <type> <id>`, then edit in the GUI (`/npc edit`) or with `/npc set …`.
The blocks below read like a config file — the field, an example value, and `#` what it does.

## Settings every type has

```yaml
# Works on EVERY type   —   /npc set <field> <value>
cooldown: 500          # ms between clicks from the same player (0 = no cooldown)
lookat: on             # head tracks the nearest player (up and down too)
permission: rank.vip   # only players with this node can see/use the NPC ("clear" removes it)
interactrange: 5       # blocks at which approach/leave actions fire (0 = off)
```

Every type can also have **holograms**, **particles**, and **click/proximity actions**. Player,
Entity, and ModelEngine additionally support **movement** (see [[Movement]]).

## Player — a real player NPC

```yaml
# Player   —   /npc set <field> <value>
name: "&aGuard"        # name shown above the NPC (supports & colors)
skin: Notch            # use this player's current skin
skinurl: https://...   #   ...or load a skin from a texture URL
skinuuid: <uuid>       #   ...or use a skin by account UUID
mirror: off            # on = every viewer sees their OWN skin (overrides skin above)
```

## Entity — any vanilla mob

```yaml
# Entity   —   /npc set <field> <value>
entitytype: zombie     # any vanilla mob: villager, warden, cow, ...
baby: off              # on = baby variant (for mobs that have one)
```

## Armor Stand — statues, poses, decorations

```yaml
# Armor Stand   —   /npc set <field> <value>
invisible: off         # on = hide the stand body (show only equipment/pose)
arms: on               # show arms (needed to hold items in the hands)
small: off             # small armor stand
baseplate: on          # show the base plate underneath
marker: off            # on = no hitbox + zero size (decoration only)
emote: none            # looping animation: wave | nod | shake | dance | bow | none
```

> **Emotes** are simple procedural loops applied on top of your static pose (a posed statue can
> still wave). The arm emotes — `wave` and `dance` — only show with `arms: on`.

Two extra commands (not `set` fields):

```
/npc equip <slot> [hand|clear]   # slots: head chest legs feet mainhand offhand
                                 #   no argument = item in your hand,  clear = empty the slot
/npc pose <part> <x> <y> <z>     # in degrees; parts: head body leftarm rightarm leftleg rightleg
```

## Floating Head — a floating/spinning head

```yaml
# Floating Head   —   /npc set <field> <value>
texture: Notch         # head skin: a player name or a texture URL
rotate: on             # spin the head continuously
rotatespeed: 5         # spin speed in degrees per tick
float: on              # bob up and down
floatamplitude: 0.2    # how far it bobs (blocks)
floatperiod: 40        # length of one bob cycle (ticks; higher = slower)
small: off             # smaller head
```

## Item Display — any item as a prop

```yaml
# Item Display (1.19.4+)   —   /npc set <field> <value>
item:                  # hold an item, then run "/npc set item" to show it
scale: 1               # size: one number, or "x,y,z" (e.g. 1,2,1)
billboard: center      # facing: fixed | vertical | horizontal | center   (center = faces you)
transform: none        # pose: none | thirdperson_left | thirdperson_right | firstperson_left
                       #       | firstperson_right | head | gui | ground | fixed
glow: FF0000           # glowing outline as a hex color   ("clear" to remove)
brightness: 15         # forced light level 0-15 (15 = fullbright; "clear" = world light)
shadowradius: 0        # ground shadow size in blocks (0 = no shadow)
shadowstrength: 1      # how dark the shadow is
viewrange: 1.0         # render-distance multiplier
```

## ModelEngine — a custom 3D model

Requires **ModelEngine R4** (the only type that uses a real, invisible base entity).
**Auto-disabled on Folia.**

```yaml
# ModelEngine   —   /npc set <field> <value>
model: my_model        # the ModelEngine model id
idleanim: idle         # animation played while idle    ("clear" to remove)
interactanim: wave     # animation played when clicked   ("clear" to remove)
```