---
name: feedback
description: 'Apply the editor''s or the client''s notes to a B-roll reel: change exactly what they named and nothing else, exclude rejected clips for good, redraw the board, and build the next version. Use when the editor gives notes on a board or an export ("slide 4 covers his face", "not me", "swap the hook", "too fast", "change the font").'
---

# feedback

**Change only what was named.** Every slide, clip, window and text position they didn't mention stays exactly as it
is. A note is never a reason to re-pick or re-cut the reel.

## Steps
1. `reel_status reel`: where the reel stands, its files (`spec.json`, `picks.json`, `copy.md`) and the exports.
2. Turn each note into the smallest change. Write the list back to the editor in one line each if a note is
   ambiguous ("slide 4 = the laptop shot?") and wait for the answer.
3. Make the changes (table below). `spec.json` is the reel; edit it directly for text position or timing.
4. `reel_draft reel` → show the new board, saying what changed per note.
5. After their OK: `reel_approve`, then `reel_build`. The export is the next `_vN`; old versions stay.

| Note | Change |
|---|---|
| "Not me" / "that's my brother" / "don't use this clip" | `library_exclude` with their words **first**, then a new pick for that slide only: `reel_shortlist` → `picks_set` for that `n` (with 2 alternates). `reel_draft` puts the new clip on that slide and places its text again; every other slide stays |
| "Other clip for slide N" (no reason given) | new pick for slide N only (`reel_shortlist` → `picks_set`); don't exclude the old clip |
| "Start later / earlier" | that slide's `start` in `spec.json` |
| "Text covers him / too close to her head" | that slide's `y` in `spec.json` (within 300–960), or `reel_draft` moves it; if no spot is clear, a new pick for that slide |
| "Too fast / too slow" | that slide's `duration` (2–4.5 s; the reel stays ≤ 90 s) |
| "Typo" / "change the words" | only if the editor gives the new words; update `copy.md` **and** the slide's text, word for word |
| "Other font" | `font` in `spec.json` for the whole reel (one font per reel); `client_style` only if they say it's for every reel |
| "Change the look for this client" | `client_style` (house rules like safe zones and the 90 s cap can't be changed) |

## Don'ts
- Don't re-pick, re-order or re-time slides nobody mentioned.
- Don't fix the copy's spelling or punctuation unless the editor says so.
- Don't build before the editor OKs the new board.
- Never overwrite an export.
