---
name: broll-reel
description: 'Make a B-roll reel for a client: on-screen text in white/black Instagram boxes over the client''s own footage, 1080x1920, slides or a quick-cut montage. Copy → picks → board → the editor''s OK → build. Use when asked for a b-roll reel, a text-overlay reel, a lifestyle montage, "cut these clips to the copy", or to make a reel from a copy doc.'
---

# broll-reel

Everything goes through the **spm-broll** MCP tools. The tools hold the house rules (text size, boxes, safe zones,
faces, timing, picking); this skill is the order of work and what to look at. Never work around a tool's refusal:
it is a house rule saying no. Tell the editor which rule and why.

**The editor** is the person you work for. They approve the copy, the board and anything that costs money.

## 0. Before the first reel on a machine
`setup_status`: work folder, ffmpeg, FilmCraft, missing fonts, clients. A missing font the client uses → ask the
editor to install it (fonts are licensed per editor: never download one). A client that isn't listed → the
`index-client` skill first.

## 1. Read the client
`client_brief "<Client>"`: brand (font, slides or montage), `brand.md` (voice, look, footage rules, past feedback),
the `Selection/*.md` rules, the last reels. Their rules beat this skill's defaults.

## 2. The copy
- The approved copy comes from the editor (usually a Google Doc: read it with the Google Drive connector,
  read-only). Use it **word for word**: typos, `…`, emoji and capitals as written. If there is no copy yet, use the
  `write-copy` skill and get the editor's OK first.
- Split it into slides: one main line per slide (white box), plus at most one secondary line (black box, it pops
  in 2 s into the slide). A year or label above the line is a black box shown at the cut. Dialogue (people talking)
  pops in box by box: give each box an `"at"` (seconds into the slide).
- Slide length follows the words (2 / 3 / 3.5 / 4 / 4.5 s); the tools set it. **A reel is at most 90 s.** Over that,
  ask the editor what to cut. Never shorten the copy yourself.
- For each slide, write 3–6 `keywords`: what the line literally shows **and** what it means ("I quit my 9-5" →
  office, laptop, freedom, beach).

`reel_start client, title, slides=[{"boxes": [{"text", "box": "white"|"black"}], "keywords": [...]}], copy=<the
whole approved copy>`. It makes `Reels/<date> <title>/` with `copy.md` and `picks.json`.

## 3. Pick a clip per slide (loop 1)
For each slide: `reel_shortlist reel, n`. The shortlist is already filtered (excluded, shaky, push-ins, A-roll,
landscape, burned-in text, no room for the text, used recently) and comes with contact sheets. Then **you choose by
eye**:
- Open the sheets (`library_sheet`) of the top candidates and, for your choice, `window_strip` (the exact window
  frame by frame).
- **Meaning first**: the shot shows what the line says or the feeling it carries, not just a shared word.
- The subject is in frame and moving from the first frame. No push-ins or zooms in the footage. Never slow-mo.
- Videos before photos; business and work footage before scenery.
- Room for text in the top half (sky, wall, plain space). No face filling the middle to top of the frame.
- At most one phone close-up per reel, never two in a row. The hook (slide 1) is a static video, 4K when there is one.
- One clip per slide; vary wide / medium / detail and location from slide to slide.
- The client's `Selection/*.md` rules win over these.

Then `picks_set reel, picks=[{"n", "asset", "start", "reason", "alternates": [2 × {"asset", "start", "reason"}]}]`.
Always give 2 alternates: loop 2 swaps to them when the text can't sit clear of people on your pick.

## 4. Draft and board
`reel_draft reel`. It checks and repairs the picks, writes `spec.json`, moves/re-wraps the text until every box is
clear of faces, heads and Instagram's zones (first, middle and last frame of each slide), checks the copy word for
word and the length, and returns the **board** (every slide with its text, as the reel will show it).

Look at every board image yourself before showing it:
- Text sits high (y 300), reads in one pass, never touches a face or a head.
- The clip shows the line. If one doesn't, pick again for that slide (`reel_shortlist`, `picks_set`) and draft again.

Then show the editor **the board images and every open point** (`open` in the report: a slide and the rule it
fails). Don't hide a warning. Ask for their OK or their notes.

## 5. Notes from the editor
Use the `feedback` skill. Change exactly what they named, nothing else, then `reel_draft` again and show the new board.

## 6. Approve and build
Only after the editor said OK to **this** board: `reel_approve reel, by=<their name>`. Any change to the spec after
that needs a new board and a new OK (the tools enforce it).

`reel_build reel, app="filmcraft"` builds the project and exports `<Name>_v1.mp4` (then `_v2`, …; an export is never
overwritten) and checks it (1080×1920, 30 fps, bitrate, audio). For Edits, `app="timeline"` writes `timeline.json`
for the Edits adapter. Tell the editor where the export is and what was checked.

## Don'ts
- Don't change the copy, ever. Don't approve a board the editor hasn't seen.
- Don't stabilise, zoom into or slow down footage to rescue a clip: pick another clip.
- Don't put text below the middle or over a face to make it fit; the tools refuse it anyway.
- Don't write anything into Google Drive. Footage is read from the Drive for Desktop mount and copied into the work
  folder only when a reel uses it.
- Don't run more than one reel's `reel_draft` at a time on the same client.
