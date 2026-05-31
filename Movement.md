# Movement & Paths

NPCs move in three ways, with precedence **motion capture → roaming → waypoint path** (Player,
Entity, ModelEngine). Vertical movement is player-like: NPCs jump up steps, walk down slopes, and
fall off real ledges.

## Waypoint paths

```
/npc path setup        # click blocks to add waypoints
/npc path mode <loop|ping_pong>
/npc path speed <blocks-per-tick>
/npc path wait <ticks>
/npc path clear
```

## Area roaming (A* AI)

```
/npc roam setup        # click two corners to define a cuboid
/npc roam mode <wander|follow|flee>
/npc roam speed <blocks-per-tick>
/npc roam trigger <blocks>   # follow/flee + greeting range
/npc roam idle <on|off>
/npc roam clear
```

Real A* bounded to your region — avoids non-solid blocks, steps up/down one block, and stops to
face players within interact range.

## Motion capture

```
/npc record start      # walk how you want the NPC to move
/npc record stop       # saves and starts replaying
/npc record clear
```

## Emotes (Armor Stand)

`/npc set emote <wave|nod|shake|dance|bow|none>` — looping procedural animations (wave/dance need
`arms: on`).