# MR_AI

Standalone generic practice-match NPC prototype. This is independently
implemented source, not a port of an existing game bot or a game patch.

## Features
- 26 generic bot names (AI_Alpha through AI_Zulu).
- Bot count, automatic team balancing, explicit red/blue team selection.
- Eight selectable roles: light, heavy, assault, sniper, fire_support,
  repair, demolition, recon.
- Optional explicit chassis selection using a host-supplied role catalog.
- Graph pathfinding with blocked-node avoidance and discrete occupancy checks.

## Example

```python
from mr_ai import BotPool

# Example identifiers only; replace with a verified host catalog.
pool = BotPool({"sniper": (1, 2)})
bots = pool.add(count=2, team="red", role="sniper", chassis_id=2)
print(bots)
pool.remove_all()
```

Run tests with Python 3.10 or newer:

```sh
python -B -m unittest -v
```

## Scope

No conversation processing, custom player personas, accounts, telemetry,
network connections, client files, proprietary assets, or private history
are included. The host must provide its own authorized integration, chassis
catalog, map graph and collision/physics handling. Combat behavior and game
integration are not implemented or verified in this preview. The example
catalog does not assert actual game chassis IDs. This preview has no
redistribution license attached.

## Optional server-side policy extension

See [SERVER_INTEGRATION.md](SERVER_INTEGRATION.md) for the separately tested
transport-neutral decision interface and server-local aggregate trainer.
