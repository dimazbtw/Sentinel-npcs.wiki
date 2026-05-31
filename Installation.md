# Installation

## 1. Install PacketEvents (required)

Sentinel-NPCs is built on PacketEvents and will not start without it.

1. Download [PacketEvents](https://modrinth.com/plugin/packetevents) and drop it into `plugins/`.

> PacketEvents is licensed separately (GPL-3.0) and is installed as its own plugin, exactly like
> ProtocolLib. If it's missing, Sentinel-NPCs disables itself on startup with a clear message.

## 2. Install Sentinel-NPCs

1. Drop `Sentinel-NPCs.jar` into `plugins/`.
2. Start the server once — it generates `plugins/Sentinel-NPCs/config.yml`.
3. **Paste your license key** into `config.yml` (see below).
4. Restart, or `/npc reload`.

Run `/npc` in-game to open the editor, or `/npc create player greeter` for your first NPC.

## License

Sentinel-NPCs uses a single license key:

```yaml
license: 'your-key-here'
```

On a valid key the console shows `License key accepted — thank you for your purchase!`. If the key
is missing or wrong, the plugin disables itself (the server keeps running) until you set a valid
one. The key is validated **locally** — no internet required. One key per purchase; keep it private.

## Optional integrations (auto-detected)

| Plugin | Adds |
|---|---|
| **PlaceholderAPI** | `%placeholders%` in holograms and action text (per-viewer) |
| **Vault** | the `MONEY:` action gate (charge players) |
| **DecentHolograms** | alternative hologram renderer (`holograms.provider: decentholograms`) |
| **ItemsAdder** | `:fontimage:` support in holograms and action text |
| **Nexo** | glyph / emoji placeholder support in holograms and action text |
| **ModelEngine (R4)** | the `MODEL_ENGINE` NPC type |