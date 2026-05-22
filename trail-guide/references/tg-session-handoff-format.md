# TG Session Handoff Format

The lean handoff format consumed by tg-rook → Hindsight pipeline. Written here so it's discoverable without reading tg-rook.py directly.

## File structure

One session per file. Full schema documented in trail-guide SKILL.md (§Session file). This reference documents the parsing assumptions tg-rook makes.

## tg-rook parser expectations

- **Lean format detection:** YAML frontmatter with `class:` field present within first 200 chars. If no frontmatter, falls back to raw-mode (whole file as `raw_content`).
- **Supported sections:** `Concepts worked`, `Struggling`, `If-then plans`, `Next session entry point`, `Patterns observed`. Unknown section headings are silently ignored.
- **Confidence extraction:** Tries to parse N/10 from concepts like `- concept — 7/10`. Invalid numbers produce a warning but don't break parsing.
- **Session metadata from frontmatter:** `class`, `subject`, `session` (ISO timestamp). These become the bank ID and payload headers.

## Payload formats sent to Hindsight

### Retain (/memories) — lean mode

```json
{
  "items": [{
    "content": "CLASS: chem1220 - SUBJECT: equilibrium - DATE: 2026-05-22T19:30\nCONCEPTS: Le Chatelier, Kc/Kp setup, ICE table execution\nSTRUGGLING: Sign on Δn flipped twice, ICE forgot to square coefficients\nNEXT: Re-probe Δn direction with one cold problem",
    "source": "tg-handoff"
  }]
}
```

Bank ID: class lowercased (e.g., `chem1220`). This must match note-intake's bank routing.

### Reflect (/reflect) — lean mode

User context is prepended by tg-rook as a static block. The dynamic query:
```
Update the longitudinal status for CHEM1220 based on this new session. Highlight what changed, what needs focus next, and flag any recurring patterns or struggles.
```

Raw mode (unrecognized format) gets different queries; see tg-rook.py `send_to_hindsight()`.

## Error handling

- tg-rook wraps the Hindsight→write chain in try/finally. Even if Hindsight returns None, the session file is marked processed.
- State tracking: `~/.hermes/tg-rook-state/<class>.json` stores list of processed filenames.
- If Hindsight is unreachable at cron time, the session sits unprocessed until the next run. No user notification.
