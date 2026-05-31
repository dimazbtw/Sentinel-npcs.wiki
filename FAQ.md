# FAQ & Troubleshooting

**Plugin disables itself on startup** — install [PacketEvents](https://modrinth.com/plugin/packetevents)
(required), and paste a valid key into `license:` (see [[Installation]]).

**NPCs don't appear** — be within `proximity.range` (default 48), check you don't have a view
permission set that you lack, and confirm with `/npc list`.

**Does it work on Folia?** — Yes. Only the **ModelEngine** type auto-disables (ModelEngine isn't
Folia-compatible).

**Do players need anything?** — No. Everything is server-side packets; only the server needs PacketEvents.

**Placeholders not per-player in holograms?** — Use `holograms.provider: packet` and install
PlaceholderAPI. The packet renderer resolves placeholders per viewer; DecentHolograms does not.

**How many NPCs can I run?** — Hundreds. Cost scales with how many are **visible at once** (in range
of players), not how many exist — lower `proximity.range` for very dense areas.

**Where is NPC data?** — One YAML file per NPC under `plugins/Sentinel-NPCs/npcs/<id>.yml`, written
automatically. Use the GUI/commands rather than editing by hand.