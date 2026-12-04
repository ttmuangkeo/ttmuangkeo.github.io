# Trim the portfolio text: say each fact once

## Why
Recruiters skim. The story page (and the room popups, which pull their text from it) is
about 2,300 words, and the same wins are repeated 3–4 times. Someone giving the site
30 seconds should still leave knowing what Tim does and why to hire him.

## Goals
- Each win lives in one home. Elsewhere it is not repeated.
- Cut the story page from ~2,300 words to roughly 900.
- Room popups get shorter for free, since they read from the story page.
- The resume carries the full detail; the site points to it.

## Non-goals
- No new sections, no layout or visual redesign, no room/game changes beyond which
  story blocks a popup shows.

## Anti-goals
- Losing Tim's voice: keep "Just a kid from Alaska." and "I'm who production problems
  get escalated to, and I build the tools so they don't have to be."
- Turning it into a bare list of numbers with no sentences (that was option C).
- Changing any fact. Every number stays consistent with the 2026-11-23 resume.

## Approaches
- A. Trim in place: shorten everything, keep the repetition. Safe, but still long.
- **B. Say each fact once (picked by Tim):** give every win one home and cut the rest.
- C. Numbers and headlines only: fastest skim, loses the personality.

## Where each thing lives (B)

| Section | Now | After |
|---|---|---|
| Trailhead (pennant) | h1, role line, 3-line bio | h1 + role line kept; bio cut to one sentence |
| Route (trail map) | 8 captions, 30–60 words each, with metrics | ~15 words each: the journey only, no metrics |
| Numbers (whiteboard) | 4 big numbers | Unchanged. This is the home for the headline results |
| Feature cards (monitors, pager) | 4 cards × 2 paragraphs | Headline + metric line + one sentence (~25 words) |
| Toolkit (toolbox) | 6 groups + internal-tools paragraph | Groups kept; internal-tools line shortened |
| Binder (field log) | 7 roles, v4.0 open with 9 long bullets | 2–3 short bullets per role (~12 words each); intro line cut |
| Clients & team (team photo) | 4 sentence-length items | 4 one-line items |
| Basecamp (truck keys) | 3-sentence intro + list | 1–2 sentence intro; list kept |
| Off-trail (camera) | 3 paragraphs | 1–2 sentences |
| Section intros | route/features/log intros | Cut or reduced to a few words |

Room popups: the pager popup currently also pulls the first two binder entries, which
repeat the feature cards. Drop those picks so it shows the two feature cards only.

## Constraints
- `_tests/check_site.py` checks specific facts are still on the page (e.g. "zero data loss",
  "Atlassian MCP", "24 hours", "1–2 hours", "10 production code fixes", 8 recoveries,
  Windermere / Berkshire Hathaway / Howard Hanna, 7 log entries with their dates and
  versions, 4 feature cards with the same titles). Keep those facts in their one home;
  update the tests only where a check is about wording rather than a fact.
- Selectors in `assets/game/panels.js` must keep matching.

## Left to the builder
- The exact wording of each trimmed line, in Tim's voice, past tense for MoxiWorks.
