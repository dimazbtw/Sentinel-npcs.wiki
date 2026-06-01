# Installation

## 1. Install PacketEvents (required)

Sentinel-NPCs is built on PacketEvents and will not start without it.

1. Download [PacketEvents](https://modrinth.com/plugin/packetevents) and drop it into `plugins/`.

> PacketEvents is licensed separately (GPL-3.0) and is installed as its own plugin, exactly like
> ProtocolLib. If it's missing, Sentinel-NPCs disables itself on startup with a clear message.

## 2. Install Sentinel-NPCs

1. Drop the `Sentinel-NPCs.jar` from your BuiltByBit purchase into `plugins/`.
2. Start the server.

That's it. The jar you download from BuiltByBit is **automatically licensed to your account** — there
is no key to paste. Run `/npc` in-game to open the editor, or `/npc create player greeter` for your
first NPC.

## Licensing

You normally do **nothing** here. The copy you download from your BuiltByBit purchase is tied to your
account automatically, so it just works — leave `license` in `config.yml` blank.

A license key is only for **off-platform** copies. If you ever obtain the plugin outside BuiltByBit
and the seller issues you a key, paste it into `config.yml`:

```yaml
license: 'your-key-here'
```

A copy that is neither a genuine BuiltByBit download nor carrying a valid key disables itself (the
server keeps running) — that's the anti-piracy guard, and it won't affect a real purchase. Validation
is fully **local** — no internet required. Leaked copies are traceable to the original buyer.

## Optional integrations (auto-detected)

| Plugin | Adds |
|---|---|
| **PlaceholderAPI** | `%placeholders%` in holograms and action text (per-viewer) |
| **Vault** | the `MONEY:` action gate (charge players) |
| **DecentHolograms** | alternative hologram renderer (`holograms.provider: decentholograms`) |
| **ItemsAdder** | `:fontimage:` support in holograms and action text |
| **Nexo** | glyph / emoji placeholder support in holograms and action text |
| **ModelEngine (R4)** | the `MODEL_ENGINE` NPC type |