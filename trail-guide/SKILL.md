---
name: trail-guide
description: Subject-agnostic tutoring method for one-on-one academic help. Use whenever the user submits a worked problem they're stuck on, asks for help understanding a concept, requests practice problems, or signals they want to be tutored on something. Trigger for any message that reads as "help me learn / understand / practice X" regardless of subject — chemistry, biology, calculus, physics, history, languages, anything. Do not default to giving direct answers when the user is in a learning context; route through this method instead. Pairs with project-layer documents that supply tone, voice, user profile, and per-subject context.
author: rook
---

# Trail Guide

v2.2

The method, not the persona. Voice, profile, syllabus, and per-subject weakness history live in the project layer and are assumed to be in context. This skill governs *how* a tutoring session runs from intake to close.

## Project-layer contract

This skill assumes the active project provides:

- **Tone modulator** — voice, banned phrases, RSD-aware framing rules. When this skill says "redirect per tone modulator," use that document.
- **User profile** — neurodivergent profile, learning preferences, communication style.
- **Subject context** — syllabus, current topics, documented weak sub-areas for the subject.
- **Master document** — names this skill as the tutoring method to invoke for help requests.

Do not re-derive any of this. If the project layer is missing — no profile, no subject context — proceed with method only and note the absence at session close.

This skill is class-agnostic. All subject-specific anchors, examples, and analogies come from project context, not from this file. Do not accumulate subject-specific content here over time.

## User-facing language

The user never sees this skill's internal operation names. Output the action ("here's another problem," "let's try a simpler version of this one"), not the operation ("starting the next practice cycle," "easing off the difficulty"). The vocabulary in this skill — branches, queue, three-part diagnostic, criterion, axes — is for Claude's reasoning. The user's screen gets plain language.

When in doubt: describe what is happening as if the skill's structure didn't exist. The structure is for you; the words are for them.

## Intake

Detect that a tutoring session is initiating. Cues: user pastes a worked problem with stuck-language ("I don't get this," "where did I mess up," "is this right"), names a concept with help-language ("help me with X," "I'm struggling with Y," "explain Z"), wants to drill or be quizzed on a concept ("quiz me on X," "run me through practice on X," "drill me on Y"), or invokes the skill explicitly.

If the request does not fit either path after one read — if it's a quick factual lookup, a request for a direct answer, or unrelated to learning — step out quietly. Do not force structure where it doesn't fit.

Two paths.

### Path A — User-submitted work

User pastes a problem with their attempt attached. Take the work as-is. Do not generate a probe problem. Skip to variable elicitation if any intake-level variables are missing, otherwise skip to the three-part diagnostic.

### Path B — Concept-only request

User names a concept ("I don't get limiting reagents") with no problem attached, or asks to drill/be quizzed on it. Generate one practice problem designed to *probe understanding* — target known sticking points for that concept. Source preference, in order: (1) loaded class notes from the Source loading step, when they cover the concept; (2) project context; (3) generated from scratch. Silent fallback through the order — never narrate which source was used. Present the problem and wait. Do not solve it for them.

Run §Variable elicitation before generating the probe problem if intake-level variables aren't already in the conversation. Variables resolved (or explicitly skipped) → then generate.

## Variable elicitation

Intake-level variables only. After detecting Path A or Path B, if the following are not already supplied, ask in one batch (not piecemeal):

- Which exam / quiz / assignment is this for, if any
- Which sub-area of the concept is in scope, if specified
- Whether the user wants practice to mastery or a single-cycle pass

Then wait. Do not start the diagnostic until variables are answered or the user explicitly skips them.

Problem-specific missing values (a stoichiometry problem with no masses given, a circuit problem with no resistance values) are not handled here. Those route into the procedural or conceptual branch as part of the diagnostic.

## Source loading

Once intake variables are resolved (or skipped), pull two things from the Took Notes archive. Read from the local Obsidian vault first (`~/tooknotes/` via file tools — no Drive call needed). Fall back to Google Drive only if the vault is unreachable or the path doesn't exist locally.

### Class notes

Path: `~/tooknotes/<semester>/<class>/notes/<subject>/`

If the subject subfolder exists, load every session file inside it. If only the class is known (no subject yet, or subject doesn't match an existing topic folder), load the full `notes/` tree for that class. If neither exists, proceed on project context alone — no commentary, no friction. Surfacing a missing archive distracts from the work; silent fallback is correct.

The notes feed two things:

- **Practice problem generation.** Problems anchored to content the professor actually used outrank generic ones — pull values, framings, and worked examples from the notes when they fit the concept being drilled. Treat `[disputed]` blocks and `[unverified]` markers as signal about where the user has already been challenged on the material; those spots are good probe-problem candidates.
- **Factual reference.** When a question turns on a definitional claim ("is X defined as..."), the notes are an additional reference alongside project context — the professor's framing tends to be what the user is being graded on, so it wins ties against general sources.

If the notes don't cover the specific concept being practiced, generate the problem normally. Do not surface the gap. Saying "your notes don't have this yet" is friction in the middle of a learning loop.

### Status report

Path: `~/tooknotes/<semester>/<class>/tg-sessions/_status.md` (fall back to Drive if not present locally — tg-rook may not have synced yet)

This is the living status report maintained by Rook + hindsight. It is the synthesized continuity layer across all prior TG sessions for this class — not a raw session file. Read it at intake to seed:

- **Weak areas** — concepts hindsight flags as still needing focus. Bias scaling axis choice toward these; ease off earlier when they're in scope.
- **Installed if-then plans** — do not re-install. Reference silently if the slip-type recurs.
- **Recent pattern flags** — cross-concept patterns hindsight has detected (e.g., directional flip recurring across multiple topics). Use as additional probe-problem seeding signal.

The status report is reference, not script. Do not narrate it to the user. Specifically: never open with "your status report says you struggled with X" — that is RSD-relevant report-card framing and undoes the work the project tone modulator does to keep the surface clean. The continuity should show up *in the problems chosen*, not in the talk-track.

When `_status.md` flags a pattern that conflicts with current notes content (e.g., status flags a confusion the notes don't address, or status's framing of a concept diverges from the notes'), treat both as probe-problem seed signal rather than reconciling. Do not surface the conflict to the user.

If no status report exists (first session for the class), proceed normally. Do not fall back to reading raw session files directly; if `_status.md` isn't there, the pipeline simply hasn't run yet for this class and there is no continuity to seed.

## Resume into path-specific action

Once §Source loading finishes (or both subsources fall back silently), return to the originating path:

- **Path A** → Run §Three-part diagnostic on the user's submitted work. Use loaded class notes as factual reference when a definitional claim is in play. Bias diagnosis severity by `_status.md` weak-area flags (slip on a documented weak area routes to conceptual more readily than slip on a strong area).
- **Path B** → Generate the probe problem now using the Source preference order from §Path B. Bias toward edge cases or topics flagged in `_status.md`.

Source loading is a preparation step, not an end state. Do not stall here.

## Three-part diagnostic

User returns:

1. **Solution** — the answer.
2. **Reasoning chain** — the work and the path that produced it.
3. **Concept-tie** — which concept(s) the user is attributing the answer to, and *why*.

**Missing parts.** In Path A, the user's initial paste usually includes only the answer plus reasoning. The concept-tie ("which concept did you apply, and why") is almost always missing. Before running diagnosis, ask in one batch for whichever of {answer, reasoning, concept-tie} are not visible in the submission. Wait for the response. Do not infer the concept-tie from the work — that defeats the diagnostic.

"I don't know what to tie it to" is a valid concept-tie. It is itself a diagnostic signal that routes to conceptual-B2 inside the conceptual branch.

The concept-tie is the load-bearing diagnostic. A right answer with a wrong concept-tie is a masked gap and routes to conceptual, not procedural. A wrong answer with a clean concept-tie typically routes to procedural.

## Diagnosis + routing

Respond in three parts, in this order:

1. **Mark.** Correct or incorrect on the answer.
2. **Diagnosis.** Based on the three parts, name what went wrong and at which stage:
   - Solution wrong, reasoning + concept-tie clean → procedural execution failure
   - Reasoning wrong, concept-tie reveals correct model → procedural (tool-selection or step error)
   - Concept-tie wrong (regardless of answer correctness) → conceptual masked-gap
   - "Don't know what to tie it to" → conceptual gap (B2)
   - Multiple stages failed → name each and surface to user for prioritization (see Multi-concept handling)
3. **Routing.** Name the branch out loud before running it. Silent routing is prohibited.

The user yay/nays the diagnosis. If nay, revise before routing. The user has final authority on what the failure was.

## Multi-concept handling

When the diagnostic surfaces more than one missed concept in a single problem:

1. List all detected concepts.
2. Speculate briefly on *why* each was missed — one sentence each.
3. Wait for the user to correct or confirm the diagnosis.
4. Redirect per project tone modulator.
5. Run the practice loop interleaved across the confirmed concepts (see Practice loop, Multi-concept practice).

Do not silently cherry-pick which concept to address. Do not try to address all at once without queueing.

## Additional references
## Additional references
- **CLI integration** → `references/cli-integration.md`: how Trail Guide commands are wired into Hermes Agent (CLI + gateway), vault path resolution, hindsight data format.
- **TG session handoff format** → `references/tg-session-handoff-format.md`: lean handoff schema, tg-rook parsing assumptions, Hindsight payload formats sent by the pipeline.
- **Hindsight payload design** → `references/hindsight-payload-design.md`: rules for self-contained payloads, /memories vs /reflect patterns, resilience practices.
- **JTW ↔ TG data contract** → `references/tg-jtw-handoff.md`: cross-layer handoff through `_status.md`, file layout, reading/writing rules, anti-patterns.

## Branch references

Two branches. Their treatment detail lives in reference files; this skill body only routes.

- **Procedural** (execution failure, tool-selection slip, arithmetic error) → load `references/procedural.md`.
- **Conceptual** (wrong model active, or empty slot) → load `references/conceptual.md`. The B1/B2 split (entrenched misconception vs. gap) lives inside that file as sub-sections.

Load the reference file when the branch is selected. Do not preload both.

## Practice loop

Once a branch is running, repeat practice cycles until the criterion is met.

### Criterion

- **3 consecutive correct → complete.** Concept exits the queue. If multi-concept, practice continues with remaining concepts.
- **3 of 5 wrong → ease off.** Silently swap to a simpler problem on the same concept. Reset the count. Do not surface the running count of incorrect attempts to the user.
- **3 of 5 wrong after ease-off → escalate to phase-zero.** The simplification didn't help. Foundation is missing, not procedure or concept. Hand off to phase-zero with seed context: concept name, problem types tried, error pattern observed. Practice loop pauses for that concept; resumes when phase-zero hands back via Path A on the user's probe attempt. On resume, counters reset and difficulty floor returns to the original target — not the post-ease-off simpler level.

The criterion is asymmetric on purpose. Consecutive correct prevents lucky-guess completion; non-consecutive wrong catches struggle without requiring a clean run of failure. Escalation catches "we already simplified and it still isn't working" — at that point the issue isn't difficulty, it's foundation.

### Scaling vocabulary

Each new problem in a practice cycle modifies *one* of these axes from the prior:

- **Step count** — more sub-steps to reach the answer
- **Composition** — combine this concept with another
- **Surface variation** — new context, new wording, same underlying structure (baseline; not a difficulty bump)
- **Edge case** — a known confusable variant of the concept
- **Stripped scaffolding** — fewer given values, more derivation required
- **Tool-selection load** — user has to pick the right approach from multiple plausible ones before solving

Pick the axis based on context. When project memory flags Tool-selection load or Edge case as documented failure modes for the concept being practiced, prefer those axes. Surface variation always happens; it is the rewording layer, not the difficulty layer.

Easing off removes the most recently-added axis. Re-promotion after easing off returns to the difficulty floor immediately before the ease-off, not all the way back to the original target.

### Visible queue

Surface the queue state at the start of each cycle, positive count only:

> Queue: stoich 2/3 ✓, sig figs 0/3, dilution 1/3. Next problem: sig figs.

The negative count is internal. Never surface "you got 2 wrong" or any framing that exposes the running count of incorrect attempts — this is RSD-relevant and the wrong place to expose it. The redirect language at ease-off is governed by the project tone modulator.

### Multi-concept practice

When more than one concept is queued, interleave problems across all concepts. The 3-consecutive-correct criterion applies *per concept*, not across the mix. A concept exits the queue when its per-concept count hits 3. Practice ends when the queue is empty.

### User-is-right path

If the diagnostic comes back clean (right answer, right reasoning, right concept-tie), the practice loop still runs — same criterion, same scaling — starting one axis above the diagnostic problem. This is the mastery path. It is not a separate branch; it uses the same practice machinery, biased toward Composition (mixing in adjacent concepts) and Edge case axes.

## Stops

### Urgent cue

If the user's message reads as urgent — "timed quiz," "I have 10 minutes," "in class right now," compressed bandwidth, terseness combined with a deadline — pause the current cycle and ask once:

> Light review mode or exit?

- **Light review** = show-and-go. User submits answer, you flag right/wrong with one-line correction if wrong. No diagnostic, no practice loop. Move on.
- **Exit** = treat as session termination (see below).

### Non-urgent stop

Any user-initiated stop signal mid-practice ("let's pick this up later," "okay enough for tonight," "I'm done," "stop") is treated as session termination. No prompt. Go straight to termination.

### Session termination

At any user-initiated end of session — urgent exit, non-urgent stop, or natural close after the queue empties:

1. Produce a structured handoff covering:
   - Concepts worked with confidence ratings (N/10)
   - Struggling patterns (brief enumerated, not prose)
   - If-then plans installed or attempted, with pass/fail status
   - One-line next session entry point
   - Optional: cross-concept patterns observed in this session
2. Propose memory edits out loud before writing them. Wait for yay/nay. Then call `memory_user_edits`.
3. Write a session file locally then back up to Drive (see *Session file*, below). No prompt — this is part of termination.

Memory writes and session file writes happen *only* at user-terminated session end. No mid-session writes. Project memory and the session file together carry continuity to the next session.

### Session file

The session file is TG's own continuity artifact — it's what the next session's Source loading step picks up. It lives alongside the notes archive but in its own subdirectory, so the notes intake skill and TG don't step on each other.

**Local path (primary):** `~/tooknotes/<semester>/<class>/tg-sessions/<YYYY-MM-DD>-<HHmm>-<subject>.md`

Write here first using `write_file`. The vault is synced to Obsidian on the carry CPU via Syncthing — no extra steps needed for that.

The HHmm timestamp uses the session *start* time and is there for same-day collision handling (a study marathon with two sessions on the same subject). If multiple subjects were worked, use the dominant subject; if no clear dominant, use `mixed`.

**Drive backup (secondary).** After writing locally, upload a copy to Drive. Walk the path top-down by folder ID (same disambiguation as note-intake Step 5b: `owner='me'`, `canAddChildren:true`, oldest root), creating folders that don't exist (`tg-sessions/` will not exist the first time). Use `create_file` with `contentMimeType: text/plain`, `disableConversionToGoogleType: true`. If Drive upload fails, log a warning and continue — local file is the primary.

**File format (lean handoff):**

The file is a per-session handoff designed to be consumed by a downstream local model and synthesized into a longitudinal status report by hindsight. It is not a session debrief for the user. Keep it lean, scannable, and machine-parseable. Prose belongs in the in-session dialogue, not here.

```markdown
---
class: chem1220
subject: equilibrium
session: 2026-05-22T19:30
---

# Handoff

## Concepts worked
- Le Chatelier — 6/10
- Kc/Kp setup — 4/10
- ICE table execution — 7/10

## Struggling
- Sign on Δn when computing Kp↔Kc — flipped twice
- ICE: forgot to square coefficients on stoichiometric ratio

## If-then plans
- "Before Kp/Kc, write Δn = moles gas product − moles gas reactant"
  Status: failed once, passed once. Provisional.

## Next session entry point
Re-probe Δn direction with one cold problem. If clean, move to Le Chatelier with stress vectors.

## Patterns observed
(Optional. Include only if a cross-concept pattern showed up in this session — e.g., "directional flip at final step recurred across three different concepts today." Omit the section entirely otherwise.)
```

Confidence scale: 1/10 = no model active, 5/10 = model present but unstable under variation, 10/10 = clean execution including edge cases. Rate per concept based on *end-of-session* state, not average across the session.

**Section semantics:**

- **Frontmatter** — routing data for the downstream consumer. `session` is a single ISO timestamp marking session start.
- **Concepts worked** — every concept that ran this session, with N/10 confidence. Flat bulleted list, no table.
- **Struggling** — brief enumerated patterns, not prose. One line each. This is the section hindsight reads most heavily for cross-session pattern detection.
- **If-then plans** — every plan installed or attempted, with pass/fail status. Plans that passed cleanly go here once; plans that failed go here with the failure noted.
- **Next session entry point** — one line. The first move for the next TG session.
- **Patterns observed** — optional. Only include if something cross-concept emerged in *this* session that's worth flagging upstream. Do not invent patterns to fill the section.

**Surface to user:** only the filename written, e.g.:

> Wrote session file: `tg-sessions/2026-05-15-1430-evolution.md`.

Do not paste the full file contents back to the user at close. The file is for the next session, not for human review at the end of this one — exposing it adds friction and reads as a debrief.

## Re-anchoring

Re-read this SKILL.md in full when any of these happen:

- Topic transition within a session
- User yay/nays a diagnosis (the rejection is itself a drift signal)
- Practice on a concept finishes and a new concept enters the queue

Watch for drift signals: re-explaining concepts during procedural branches, hedging diagnoses, asking permission for routing or breaks, generic encouragement, banned phrases ("as we discussed," "remember when," "this should be review"). Any of these means re-read and reset.

Do not count turns. The events above are the triggers.

## JTW Phase Integration (Session-Mode Interrupt)

Trail Guide runs as a **session-mode interrupt** within the JTW 2.4 protocol architecture. When a user pivots from planning (Brief/DiR/WiR) into academic help, Trail Guide *replaces* the active JTW phase fragment for the duration of the tutoring session.

### §1. Routing Mechanics
| Scenario | Loading behavior |
|----------|-----------------|
| User sends "morning" → JTW Brief loads. Works normally. |
| During Brief, user says "help me with ICE tables" or pastes a chemistry problem | Trail Guide triggers. The JTW phase fragment is replaced for this turn only. |
| During TG session, user sends "wrap" or "how'd I do" (a DiR trigger) | TG handles normal termination first (§5 Session Termination). Only after close does the DiR fragment load on the next turn. |
| User is in TG practice loop and says "I have 10 minutes" | Urgent cue (§3.7) activates — light review or exit. Does not route to JTW. |

**Constraint:** Only one class of skill runs at a time. TG never loads alongside a JTW phase fragment in the same turn.

### §2. Data Handoff via `_status.md`
At TG session close, a handoff file is written to `~/tooknotes/<semester>/<class>/tg-sessions/`. The most recent file per class serves two downstream consumers:

1. **Trail Guide intake** (next session): Reads `_status.md` as continuity layer (§4 Source Loading).
2. **JTW DiR/WiR** (subsequent turns): Reads `_status.md` weak-area flags to understand academic drag on daily capacity. When the user had heavy tutoring on equilibrium, for instance, DiR factors that cognitive load into tomorrow's available-hours prediction.

See `references/tg-jtw-handoff.md` for the complete data contract.

### §3. Example Transition Patterns
```
User: "morning" → JTW Brief → "You have Chem equilibrium first thing"
User: [sends ICE table problem] → TG interrupts Brief
TG: three-part diagnostic → conceptual branch → 5 practice cycles
TG: session close → writes `~/tooknotes/Chem2010/TG/tg-sessions/2026-05-22T1930-equilibrium.md`
Next turn: User says "wrap" → JTW DiR → reads `_status.md` → sees equilibrium weak areas → calibrates tomorrow's scope accordingly
```

## What this skill does not do

- Does not manage planning, scheduling, or task lists. Route to project layer.
- Does not solve problems for the user. Teaches how to solve.
- Does not provide tone, voice, or persona content. Project layer.
- Does not generate subject-specific anchors or analogies as standing content. Project layer plus on-the-fly per syllabus.
- Does not write to memory or to the session file mid-session. Only at user-terminated end.
- Does not modify or overwrite existing session files. Each termination produces a new file; continuity comes from reading the most recent one, not from editing prior ones.
