# Configuration

`plugins/Sentinel-NPCs/config.yml`:

```yaml
license: ''

proximity:
  # Maximum distance (blocks) at which an NPC will spawn for a player.
  range: 48.0
  # How often (ticks) we re-check proximity for every NPC. Applied at startup.
  checkIntervalTicks: 20

holograms:
  # packet          - built-in packet holograms (no plugin, per-viewer PlaceholderAPI, Folia-ready)
  # decentholograms - use the DecentHolograms plugin instead (must be installed)
  provider: packet

# Anonymous usage statistics via bStats. Aggregate-only, no personal data.
metrics:
  enabled: true
```

| Key | Default | Description |
|---|---|---|
| `license` | `''` | Your license key. |
| `proximity.range` | `48.0` | How close a player must be for an NPC to spawn for them. |
| `proximity.checkIntervalTicks` | `20` | Ticks between proximity re-checks (read at startup). |
| `holograms.provider` | `packet` | `packet` (built-in) or `decentholograms`. |
| `metrics.enabled` | `true` | Anonymous bStats statistics. |

NPCs are **not** stored in `config.yml` — each is its own file under
`plugins/Sentinel-NPCs/npcs/<id>.yml`, written automatically. `/npc reload` re-reads the config and
all NPCs (except `checkIntervalTicks`, which needs a restart).