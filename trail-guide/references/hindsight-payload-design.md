# Hindsight Payload Design Rules

The lesson from the tg-rook pipeline debug (2026-05-20): payloads sent to Hindsight must carry their own instructions so downstream consumers don't have to infer intent.

## Two-endpoint pattern

- **`/memories` (retain)** — stores data. Without an instruction, Hindsight banks it flatly. A direct bank query will see raw uncontextualized content.
  - **Rule:** Always include an explicit instruction prefix in the content payload.
  - Format: `"INSTRUCTION: <what the model should do with this>\n<actual content>"`
  - Example: `"INSTRUCTION: Flag any claims about Δn directionality — this is a documented weak area. Notes cover Kp↔Kc setup for equilibrium reactions."`

- **`/reflect` (reasoning)** — triggers synthesis (e.g., status report). Benefits from user context so pattern analysis runs through the right lens.
  - The tg-rook cron injects a static `USER_CONTEXT` block (dyslexia/RSD/concept gap) into every reflect query.
  - This lives in `scripts/tg-rook.py`, not here.

## What "self-contained" means

A payload is self-contained when a downstream consumer can process it without needing:
1. Access to the original conversation
2. Knowledge of what came before
3. An external prompt template

The test: can a blank-slate model read the payload and know both *what happened* and *what to do with it*?

## Design decisions logged

- **Dyslexia/misattribution awareness** — Pattern analysis must distinguish execution lapses from conceptual gaps. Codified in tg-rook's USER_CONTEXT block.
- **Finally-block resilience** — Session state must be marked processed even if Hindsight goes down, to prevent infinite reprocessing on cron ticks. A separate recovery path handles backfill.
