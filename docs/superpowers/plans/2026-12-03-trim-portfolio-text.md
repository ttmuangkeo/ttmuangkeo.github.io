# Trim Portfolio Text Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Cut the story page (and so the room popups) from ~2,300 words to roughly 900 by giving each fact one home.

**Architecture:** All copy lives in `story/index.html`; room popups clone story nodes by selector (`assets/game/panels.js`, `panelContent` in `assets/game/room.js`). Edit copy in place, keep every class/selector the popups and tests use.

**Tech Stack:** Static HTML, Python checks (`_tests/check_site.py`), Node tests (`_tests/game.test.mjs`).

**Spec:** `docs/superpowers/specs/2026-12-03-trim-portfolio-text-design.md`

## Global Constraints

- Keep verbatim: h1 "Just a kid from Alaska." and the hero role line.
- No fact changes; MoxiWorks roles in past tense.
- Facts the checks require stay on the page: 8+ yrs, Jun 2024, Nov 2026, Dec 2018, 500K+, ~400, 800+, ~200, "10 production code fixes", Windermere, Berkshire Hathaway, Howard Hanna, 8 recoveries, "zero data loss", "Atlassian MCP", "24 hours", "1–2 hours".
- 7 log entries with the same summaries/versions; only v4.0 open. 4 feature cards with the same h3s. 4 `.numbers li[data-board]`. ≥6 toolkit groups.

## Review Focus

- Popups on phone width: binder and feature popups should no longer need long scrolling.
- Every `pick` selector in `panels.js` still matches a node (a missing node is silently skipped).
- Whiteboard overlay still reads `data-board` values.
- Story page still renders with JS off (no `.reveal` changes).
- No fact repeated across numbers board, feature cards and binder beyond its home.

---

### Task 1: Word budget check

**Files:** Modify `_tests/check_site.py`

- [ ] Add `test_word_budget`: visible words in story `<main>` (SVG stripped) ≤ 1000; each `.feature` card ≤ 45 words; each `details.entry .entry-body` ≤ 3 `li`; each `.stop-caption` ≤ 25 words.
- [ ] Run `python3 _tests/check_site.py` — expect `word_budget` FAIL (~2,280 words).

### Task 2: Cut the copy

**Files:** Modify `story/index.html`, `assets/game/panels.js`

- [ ] Trailhead: bio to one sentence. Route: intro to one line, captions to ≤ 25 words, journey only.
- [ ] Features: intro cut; each card = metric line + one sentence; toolkit "built" line shortened.
- [ ] Log: intro cut; ≤ 3 short bullets per entry; clients items to one line each.
- [ ] Basecamp intro to 1–2 sentences; off-trail to 1–2 sentences.
- [ ] `panels.js`: drop the two `#log .entry ... .entry-body` picks from `pager`.
- [ ] Run `python3 _tests/check_site.py` and `node --test _tests/game.test.mjs` — expect all PASS.

### Task 3: Check it in the browser

- [ ] Open story page and room; open binder, monitors, pager, pennant popups at desktop and phone width; confirm content shows and reads short.
