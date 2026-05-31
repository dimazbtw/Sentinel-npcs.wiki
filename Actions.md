# Actions & Triggers

Actions run on **click** (left/right) and on **approach/leave**. Effects do things; **gates**
conditionally stop the rest of the chain.

```
/npc action <left|right|approach|leave> <add <type> <payload…>|remove <i>|list|clear|up <i>|down <i>>
```

For `approach` / `leave`, set `/npc set interactrange <blocks>`.

## Effects

```text
# /npc action <left|right|approach|leave> add <TYPE> <payload>
MESSAGE   <text>                 # chat message (& colors)
COMMAND   <command>              # runs as the player
CONSOLE   <command>              # runs from console (use %player%)
SOUND     <NAME> [vol] [pitch]   # plays a sound
TITLE     <title>|<subtitle>     # title / subtitle (subtitle optional)
ACTIONBAR <text>                 # action-bar message
DELAY     <ticks>                # waits before the next actions
GUI       <key>                  # opens a custom GUI (registered via the API)
TRIGGER   <name> [arg]           # fires a hook (registered via the API)
```

## Gates (stop the chain if the condition fails)

```text
PERMISSION  <node>               # continue only if the player has the node
CHANCE      <percent>            # continue with this % probability
COOLDOWN    <seconds> [key]      # per-player cooldown (optional shared key)
MONEY       <amount>             # charge via Vault; stop if they can't pay
PLACEHOLDER <%papi% OP value>    # continue if true (OP: >= <= == != > <  or  contains)
```

## Example — a shop button with cooldown & cost

```
/npc action right add COOLDOWN 3
/npc action right add MONEY 100
/npc action right add MESSAGE &aPurchased! &7-100 coins
/npc action right add SOUND ENTITY_PLAYER_LEVELUP 1 1
```

All action text supports `&` colors, PlaceholderAPI, and **ItemsAdder / Nexo** glyph placeholders.