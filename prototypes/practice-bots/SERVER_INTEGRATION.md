# Server-side practice bot policy (version 1)

This independently implemented extension is an interface and a count-based
behavior-cloning baseline. It does not contain recovered game code, a game
runtime, a production endpoint, or a verified port of another client.

## Architecture

The operator retains original match records on the authorized server.
Only approved, pooled state/action count records enter the local trainer.
The server stores the resulting policy and returns abstract tactical intents.
The practice host executes those intents using its own authorized engine
adapter, navigation graph, visibility checks, chassis catalog, and physics.
No raw training records or model file are sent to the client.

## Data contract

Each newline-delimited JSON object has exactly three fields: state, action,
count. Example (synthetic only):

```json
{"state":{"role":"assault","health_band":2,"enemy_band":1,"ally_needs_repair":false,"objective_pending":true},"action":"hold","count":20}
```

Roles match the original generic roster module. Health bands are low (0),
medium (1), and high (2). Enemy bands are no visible enemy (0), close (1),
and far (2). Define thresholds and observation timing in the host adapter
before collecting data. The other features are booleans. Actions: advance,
engage, hold, retreat, support. Engage requires a visible enemy. Support
requires the repair role and an ally needing repair. This is not an aim
controller or hit simulator; the engine remains authoritative.

No names, persistent player IDs, chat, timestamps, individual trajectories,
addresses, or free-text fields are accepted. The operator must verify lawful
use, aggregate across sufficiently many participants and sessions, exclude
player-specific behavior profiles, and assess reidentification risk.
A count threshold of ten is a minimum action-support filter, NOT a privacy
guarantee. Keep datasets and trained policies out of public repositories.
A fixed allowlist is not proof that source data were collected with consent.

## Training and serving

With approved aggregated JSONL stored privately on the server:

```sh
python -B train_server.py approved_aggregates.jsonl new_policy.json
```

The trainer counts weighted action frequencies per discrete observation.
It chooses the most frequent legal action with at least ten observations,
with deterministic tie breaking. Unseen or insufficient-support states use
the fallback policy. This is simple supervised imitation, not reinforcement
learning. Separate evaluation sessions from training; compare to the
rule baseline before any actual deployment. No trained model is bundled.

```python
from brain_bridge import ServerBrain, choose_intent
from train_server import load_model

brain = ServerBrain(load_model("new_policy.json"))

# In-process illustration only. Replace with an authenticated host transport.
def request(message):
    return brain.handle(message, authorized_practice=True)

state = dict(role="assault", health_band=2, enemy_band=1,
             ally_needs_repair=False, objective_pending=True)
intent = choose_intent(state, tick=4, transport=request, practice=True)
```

The request contains only protocol version, game-tick sequence, and the
allowlisted observation. The response contains version, tick, and action.
The host must derive practice authorization from trusted session state,
authenticate requests, bind replies to the correct bot/session, set
deadlines, rate limits and transport protection, and reject ranked matches.
The supplied transport callback must enforce its own timeout; the library
does not create sockets or terminate a blocking callback. No production
server adapter, packet protocol or API address is assumed. Map game time
to a monotonic tick in the adapter; existing 32 ms input changes have not
been recovered or verified. Invalid, stale or unavailable replies select
a safe rule-based fallback. This does not guarantee collision-free movement
or actual combat fidelity.

## Validation

Run `python -B -m unittest -v` with Python 3.10 or newer.
All new test observations and counts are synthetic. No live server access,
game integration, raw user records, or real-data learning result is claimed.
Use only in an operator-authorized practice environment.
