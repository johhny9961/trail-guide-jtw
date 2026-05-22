---
name: jtw-time
description: "Time-anchored task handling: cron jobs, daily briefs, and any server-side run that references 'today', 'tomorrow', or relative times. Prevents date guessing by injecting real local date/time."
tags: [jtw, time-anchoring, cron, date-anchor]
---

# JTW Time Anchoring

**Problem:** Server-bound models have no internal clock between turns. When a cron job or background agent run references "today," "tomorrow," or "next week," the model guesses from its training cutoff — not from the actual date. This produces wrong dates in briefs, calendar queries, and scheduling output.

**Solution:** Inject the current local date/time as an explicit first-step directive before any time-referential work.

## Core Pattern

Every cron job or background task that produces user-facing content referencing relative dates must:

1. **Run a date script first** via terminal:
   ```bash
   bash ~/.hermes/scripts/jtw-brief-header.sh
   ```
   Output example: `[JTW DATE ANCHOR] Current time in MST: 2026-05-21 Wednesday 07:03 AM MST`

2. **Use ONLY the returned date** for all "today"/"tomorrow" references. Add to prompt:
   > ## CRITICAL: Date Anchor — You MUST run this first
   > Execute: `bash ~/.hermes/scripts/jtw-brief-header.sh`
   > Use the date from that output for all time references. Do NOT use your internal clock.

3. **Always specify timezone explicitly** in `gapi` / `date` commands:
   - MST = `America/Denver` (UTC-7 standard; UTC-6 during DST)
   - Example: `--start "2026-05-22T00:00:00-07:00"`

## Pitfalls

| Mistake | Fix |
|---------|-----|
| Prompt says "Generate today's brief" with no actual date | Always prepend `jtw-brief-header.sh` output as a hard constraint |
| Calendar queries omit `TZ=America/Denver` | Every `gapi calendar` query needs explicit offset |
| Model outputs "Friday" when it's actually Thursday | The date script runs *before* model sees the prompt — fixes this |
| Cron job lacks `terminal` toolset | Add `"terminal"` to `enabled_toolsets` so the script can execute |

## Cron Job Setup Checklist

When creating a new JTW-time cron job:

1. Script exists: `~/.hermes/scripts/jtw-brief-header.sh`
2. Prompt starts with date-anchor directive (see Core Pattern step 2)
3. `enabled_toolsets` includes `"terminal"` (not just `"web"`)
4. Schedule uses UTC but accounts for user timezone: 7 AM MST = `0 13 * * *`
5. Test run before relying on it: `cronjob action=run job_id=<id>`

## Integration with Other JTW Skills

- **jtw-brief** (morning intake): Uses jtw-time as its time source
- **jtw-dir** (day-in-review): Uses jtw-time for "today" reference
- **jtw-calendar**: Always pairs with jtw-time anchors in cron contexts

See also `references/mst-conversion-table.md` for MST/UTC conversion and DST caveats.
