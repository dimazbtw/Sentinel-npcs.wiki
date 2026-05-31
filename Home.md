# Sentinel-NPCs

High-performance, fully packet-based NPC system for **Spigot / Paper 1.20.1 – 1.21.x and Folia**.

With one exception (ModelEngine), no real Bukkit entities are ever spawned — each NPC exists only as
packets sent to players within range, so it stays light even with hundreds of NPCs.

## Pages

- [[Installation]] — install PacketEvents, the plugin, and your license key
- [[Configuration]] — `config.yml` reference
- [[Commands]] — every command + permissions
- [[NPC Types]] — each type and what its settings do
- [[Actions]] — click & proximity actions and conditional gates
- [[Holograms]]
- [[Movement]] — paths, roaming, motion capture, emotes
- [[Particles]]
- [[FAQ]]

> Developer API? See the repository **README**.

## Requirements

| | |
|---|---|
| Server | Spigot / Paper / **Folia** 1.20.1 – 1.21.x · Java 17+ |
| Required | [PacketEvents](https://modrinth.com/plugin/packetevents) (free) |
| Optional | PlaceholderAPI · Vault · DecentHolograms · ItemsAdder/Nexo · ModelEngine R4 |

Players need nothing — everything is server-side packets.