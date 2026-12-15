---
name: index-client
description: 'Set up a client and index their footage from Google Drive (Drive for Desktop) once, so reels can pick from it: previews, steady windows, contact sheets and a description of every clip. Use when adding a new client, when a client''s Drive folder got new footage, or when asked to index, refresh or describe a client''s library.'
---

# index-client

Footage stays in the client's Google Drive. The tools read it through the **Drive for Desktop** mount, keep a small
preview and a contact sheet per clip in the editor's work folder, and copy an original only when a reel uses it (and
never twice). **Nothing is ever written to Google Drive.** The Google Drive connector is used only to find folders
and their IDs.

## New client (once)
1. Find the client's footage folder(s) with the Google Drive connector (search by name) and note each folder's ID.
2. `client_add name="<Agency>/<Client>", sources=[{"id": "<folder id>", "name": "<folder name on Drive>"}]`.
3. Shared folders: the editor adds a **shortcut** to each one in their own My Drive (Drive web: right-click ›
   Organize › Add shortcut). Until then the folder isn't on the mount. Never do it for them.
4. Fill in `brand.md` (in the client folder) with the editor: voice, look, font, what footage to use and avoid,
   past feedback. Ask; don't invent. Set the font / slides-or-montage with `client_style` once the editor says.
5. Optional: `Selection/*.md` in the client folder, the client's own picking rules in plain words.

## Index (first time, and whenever footage was added)
1. `library_scan client`: new, unreachable, duplicate and removed files. Unreachable → the shortcut is missing or
   Drive for Desktop isn't running.
2. `library_index client, limit=10`, repeated until nothing is left. Each new clip is read once (fingerprint, preview,
   shake profile, steady windows, contact sheet). Big folders take a while; online-only files download as they're read.
3. Describe every new clip:
   - `library_overview client, kind="video"` (then `"image"`): pages of contact sheets. Green = steady, red = shaky.
   - For each page, `library_describe client, assets={"<asset>": [{"start", "end", "desc", "tags"}]}`.
   - Split a clip where the shot content changes. `desc` = one concrete sentence: who, what, where, light or mood
     ("Ben walking along a marina at golden hour, tracking shot from behind").
   - 4–8 `tags`: the literal content (marina, yacht, laptop) **and** what it can express (freedom, wealth, routine).
   - Tag `not-broll` (raw talking-head recordings, thumbnails), `shaky`, `landscape`, `same-as:<asset>`
     (duplicates). Picking skips those.
   - Only what is visible. Note text or logos in frame. Photos get one segment with no times.
4. `library_pending client` must come back empty before picking for a reel.

## When the editor rejects a clip
"Not me", "that's my brother", "don't use this": `library_exclude client, assets=[...], reason="<their words,
verbatim>", reel="<reel folder>"` at once, before picking again. It is excluded for good: search, picking and
indexing never bring it back.

## Don'ts
- Don't write to Google Drive: no shortcuts, uploads, renames or trashing.
- Don't copy originals in bulk "just in case".
- Don't re-describe clips that already have descriptions; fix them only when they're wrong.
- One indexing job per client at a time.
