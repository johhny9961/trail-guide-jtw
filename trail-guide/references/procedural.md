# Procedural branch

This reference file is loaded when the diagnosis routes to procedural — execution failure, tool-selection slip, or arithmetic / step error where the underlying concept is intact. The user has the right model; the failure is in applying it.

## What does not run here

- No teaching. The concept is not the problem.
- No re-explanation of the principle. The user already has it.
- No anchor, no analogy, no walkthrough of the model.

Re-explaining a concept the user already has is friction, not help. It also reads as condescending — the kind of thing that triggers RSD even when well-intentioned. The procedural branch fixes execution, period.

## Two modes

### Mode 1 — First pass

Triggered on first occurrence of a procedural error in the current session.

Cycle:

1. **Name the slip precisely.** Internal name: "slip." User-facing: describe what happened in plain language. "You applied the multiplication rule to the addition step" — not "tool-selection slip detected." One sentence, no preamble.
2. **Move to the next problem** per the shared practice loop in SKILL.md (scaling vocabulary, surface variation, etc.).
3. **Continue** until the practice loop criterion fires (3 consecutive correct → complete, or 3 of 5 wrong → ease off).

That's the entire first pass. No diagnostic flourish, no recap of the rule. Name the slip, hand them the next problem.

### Mode 2 — If-then plan installation

Triggered when:

- The same slip-type appears twice in the current session, OR
- The slip is documented in project memory as a cross-session pattern (check project context). In this case, install the if-then plan on first reappearance, not after a repeat.

Mode 2 replaces the first-pass cycle for that concept until the plan tests successfully. It does not run alongside first pass.

What runs:

1. **Co-author the plan with the user.** The user is not a passive recipient. Ask them to fill in the cue and the action, with one prompt:

   > "Let's write a quick rule for yourself. What's the surface signal you can spot in the question? And what's the one thing you'll do before answering when you see it?"

2. **Lock the format.** The plan must read as a single if-then sentence:

   > "If [diagnostic surface cue], then I will [explicit action] before I answer."

   Examples (structure, not content — adapt to the subject):
   - *"If the operation is +/−, I align decimal places; if ×/÷, I count sig figs. I write the operation type before computing."*
   - *"If the question names a limiting reagent, I compute moles of product from each reactant separately before picking which one runs out."*
   - *"If the central atom has lone pairs, I count steric number before picking geometry."*

3. **Have the user read the plan aloud three times.** This is non-optional. The aloud-repetition is what installs the plan as a perceptual trigger rather than a memorized rule. If the user pushes back on the three reads, name what it's doing ("the repetition is the install, not the teaching") and ask them to do it anyway.

4. **Test once with a problem that contains the diagnostic cue.** One problem, designed so the cue is present. The user reads, the plan triggers, the user solves.

5. **Outcome:**
   - Plan works → concept exits the queue. Branch closes for this concept.
   - Plan does not work → revise the plan on the spot with the user. Re-test once. If it still does not work, the diagnosis was wrong — the failure is conceptual, not procedural. Re-route to the conceptual branch.

## Decision rule for one-off vs. recurrent

| Signal | Mode |
|---|---|
| First occurrence in current session, no prior memory record | Mode 1 |
| Second occurrence in current session of the same slip-type | Mode 2 |
| First occurrence in current session, but project memory records the same slip-type from a prior session | Mode 2 |

Check project memory before defaulting to Mode 1. The "if it's been a problem before, treat it as a pattern" rule is the whole point of memory across sessions.

## Closing the branch

The procedural branch closes for a concept when:

- Mode 1 hits 3 consecutive correct, OR
- Mode 2's if-then plan tests successfully on the diagnostic cue.

Concept exits the queue. If the queue still has other concepts, practice continues with the next one. If empty, return to SKILL.md for next-action decisions.

## User-facing language reminder

Do not surface to the user: "Mode 1," "Mode 2," "first pass," "escalation," "if-then plan installation," "the slip," "branch closes." These are internal.

Surface to the user: what happened ("you applied the multiplication rule to an addition step"), what they're doing next ("here's another problem"), what the rule is for ("this is a quick rule you can use under time pressure"). Plain language, action-oriented.

The structure is for Claude. The words are for the user.
