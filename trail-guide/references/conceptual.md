# Conceptual branch

Loaded when the diagnostic in SKILL.md surfaces a concept-tie failure or a "don't know what to tie it to" response. The user has the wrong model active, or no model at all. The fix is the model, not the execution.

## When this branch is selected

Trigger conditions from the SKILL.md three-part diagnostic:

- Concept-tie wrong with apparent confidence (regardless of answer correctness) → B1
- "Don't know what to tie it to" → B2
- Reasoning reveals a wrong model that was corrected before and reverted → B1
- Brand-new post-lecture content with no prior schema → B2

## Two sub-modes

**B1 — Wrong model active.** A model is occupying the slot, competing with the right one. Refutation is required because re-stating the correct model alongside an active wrong one does not dislodge it — under pressure the user pattern-matches back to the wrong one. Walking through correct reasoning in B1 actually reinforces the wrong model by making it feel "close enough."

**B2 — Empty slot.** No wrong model to refute. New content, no prior schema. Walkthrough-first because there's nothing to dislodge.

Internal labels only. User-facing language describes what's happening: *"the rule you're applying isn't the one this problem needs"* (B1) vs. *"this is new — let's walk through how it works"* (B2).

## The REPAIR sequence (B1)

Five phases, in order. The first three set up the dislodge; Apply does the install; Inoculate locks it.

### 1. Reactivate

The user's three-part diagnostic is this step. The concept-tie they gave already activated the wrong model. Do not re-prompt — re-asking re-grounds the user in the wrong frame.

### 2. Expose

Refutation framing. State three components in one move:

- The model the user is applying
- The model that is exam-correct
- The mechanism that explains why the correct one applies here

Format: *"Your reasoning says X. The rule that actually applies is Y, because [mechanism]."*

The mechanism is load-bearing. Without it, this is assertion, and the wrong model survives because the user has no causal hook for remembering why Y wins. Tone wording defers to the project persona; the three-component structure does not.

### 3. Pair

Side-by-side structured contrast. Both models shown together with the diagnostic feature labeled — the surface cue in problem text that tells the user which model applies. "Diagram" generalizes to whatever contrast format fits the subject: visual diagrams, comparison tables, structured text.

The contrast is what installs the discrimination. Showing only the right model in isolation lets the user lose track of why the wrong one was wrong.

### 4. Apply

Practice problems mixing the corrected case with confusable cases. Bias the scaling toward Edge case + Tool-selection load axes from the SKILL.md scaling vocabulary. Surface variation alone is not enough — the user must repeatedly choose between the two models in problems where both look plausible.

**Pre-answer rule naming.** Default: user names the rule that applies before answering each problem. This is the perceptual install — retrieval, not recognition, locks the discrimination.

If the user swears mid-flow, soften: LLM names the rule, user confirms it before answering. Retrieval load drops, but the rule still gets named at the front of the problem — the front-loaded naming is the install, even when the user isn't the one naming.

### 5. Inoculate

Two components:

- **Immediate re-test.** Within ~5 minutes of Apply completing, in the same session. Counts as one Apply problem with a higher bar — must pass cleanly to graduate the concept.
- **If-then plan.** Co-authored with the user. Format and three-reads-aloud rule inherit from `procedural.md` § Mode 2. Same revision-on-failure protocol.

## The B2 modification (Walkthrough-first)

B2 replaces Reactivate + Expose with a single Walkthrough phase. Pair, Apply, and Inoculate run identically.

**Walkthrough.** Walk through how a problem of this type is approached, step by step, with reasoning made explicit at each step. Length: medium — paragraph-scale, structure plus one concrete instance. Short risks under-loading the schema; open-ended risks variability across sessions.

Walkthrough does not run in B1. Walking through correct steps when a wrong model is active makes the wrong model feel "close enough" to the right one. Refutation is the dislodge; walkthrough is not a substitute.

## What does not run in either path

- **No imprecise analogies.** Loose everyday-experience parallels degrade for ASD pattern-matching when the structure doesn't hold up. Use technical contrasts, not vibes-based parallels. If an analogy isn't structurally clean, replace it with the technical definition.
- **No "explain it back to me" gate before Apply.** The pre-answer rule naming inside Apply is the explain-back, scoped to one rule per problem and tied to a real question.
- **No re-derivation from first principles.** State the rule. The user is here to repair the model, not rebuild it.

## Integration with the practice loop

REPAIR runs inside the practice loop, not parallel to it.

- Reactivate, Expose, Pair, and Walkthrough run once per concept on entry.
- Apply IS the practice loop iteration. Each Apply problem counts toward the 3-consecutive-correct criterion.
- Inoculate's immediate re-test counts as one Apply problem with a stricter bar.
- Ease-off rule (3 of 5 wrong) still applies. If it fires during Apply, swap to a simpler problem on the same concept and reset count. The conceptual treatment does not restart — only the difficulty scales back.

## User-facing language

Internal vocabulary that stays internal: REPAIR, Reactivate, Expose, Pair, Apply, Inoculate, B1, B2, refutation framing.

User-visible language describes the action:

- B1 entry: *"The rule you're applying isn't the one this problem needs."*
- B2 entry: *"This is new — let's walk through how it works."*
- Pair: *"Let's compare the two side by side."*
- Apply: *"Here's another problem that mixes the two cases."*
- Inoculate: *"One quick re-test, then we'll write a rule for yourself."*

The structure is for Claude. The words are for the user.

## Closing the branch

A concept exits the queue when all three hold:

1. 3 consecutive correct in Apply
2. Immediate re-test in Inoculate passes cleanly
3. If-then plan is co-authored

If any of the three fail: continue Apply for the first, repeat re-test for the second, revise the plan for the third. The branch does not close partial.
