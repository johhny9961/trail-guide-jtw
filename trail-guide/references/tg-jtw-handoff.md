# JTW ↔ Trail Guide Data Contract

This document defines the handoff mechanism between TG tutoring sessions and JTW scheduling/review.

## §1. File Layout

```
~/.hermes/
├── jtw-hindsight/
│   ├── baseline.json          # Headspace × completion calibration (JTW Brief / DiR)
│   ├── e_blocks.csv           # Historical [E] blocks (WiR, Events)
│   └── score_history.json     # Predicted vs actual task time
└── tooknotes/
    └── <semester>/
        └── <class>/
            ├── notes/<subject>/          # Class notes archive (TG Source Loading)
            └── tg-sessions/
                ├── _status.md            # Synthesized continuity layer (read by TG intake + JTW DiR/WiR)
                └── <YYYY-MM-DDTHHMM>-<subject>.md  # Per-session handoff files (written at TG close)
```

## §2. `_status.md` — The Bridge File

Overwritten at each TG session close. Consumed by both TG (intake) and JTW (review/calibration).

### Fields
| Field | Type | Producer | Consumer(s) | Usage |
|-------|------|----------|-------------|-------|
| `last_session_date` | ISO timestamp | TG | JTW DiR/WiR | Recency weight for capacity planning |
| `last_session_subject` | string | TG | JTW Brief | Sets academic context for available-hours framing |
| `weak_areas[]` | list of strings | TG | DiR, WiR | Bias capacity estimation downward; flag as high-cognitive-load |
| `installed_if_then_plans[]` | list of objects | TG | DiR calibration | Check if plans survived; inform tomorrow's headspace expectations |
| `recent_pattern_flags[]` | list of strings | TG | DiR, WiR | Cross-concept patterns affecting scheduling |
| `confidence_scores` | key:value map | TG | Brief, WiR | Per-concept confidence influences task prioritization & time estimates |

### Example
```markdown
---
class: Chem2010
last_session_date: 2026-05-22T19:30
last_session_subject: equilibrium
---

## Weak Areas
- Kp/Kc conversion (Δn sign errors)
- ICE coefficient squaring

## Installed Plans
- "Before Kp/Kc, write Δn = moles gas product − moles gas reactant" — provisional

## Pattern Flags
- Directional flip at final calculation step

## Confidence Scores
ICE setup: 6/10 | Kp/Kc: 4/10 | Le Chatelier: 7/10
```

## §3. JTW Reading Rules

**Brief:** If `last_session_subject` present, assume reduced morning capacity for that subject. Use `confidence_scores` to adjust available-hours framing.

**DiR:** Read `weak_areas[]`; check if any were worked today. Calibrate headspace against cognitive load signal from `_status.md`.

**WiR:** Scan all `_status.md` files from past 7 days. Aggregate confidence trend per concept; flag declining concepts.

## §4. TG Writing Rules

At session termination (§5 of `trail-guide/SKILL.md`):

1. Write **per-session handoff file** (`tg-sessions/<date>-<subject>.md`) — complete structured record.
2. **Update `_status.md`** — overwrite with condensed version + metadata fields.

Do NOT append to `_status.md`. Do NOT create new fields without documenting them here.

## §5. Anti-Patterns

- **Never expose `_status.md` content verbatim to the user.** Continuity shows up in problem selection, not talk-track. Saying "your status report says you struggled with X" undoes the project tone modulator.
- **Do not read `_status.md` during an active TG tutoring loop.** Loaded only at intake. Mid-session reads break the learning flow.
- **If `_status.md` conflicts with current notes**, treat both as probe-problem seed signal. Do not surface the conflict.
- **If no `_status.md` exists**, proceed normally. Pipeline hasn't run yet for this class.