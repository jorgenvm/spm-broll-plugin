# spm-broll

A Claude Code plugin for the agency's editors: **B-roll reels for clients**. On-screen text in white and black
Instagram-style boxes over the client's own footage, 1080×1920, made from Claude Code on your Mac.

You give Claude the client and the approved copy. It picks a clip for every slide from the client's Google Drive
footage, places the text clear of faces and Instagram's buttons, and shows you a board. After your OK it builds the
reel.

## What it can do
- **Index a client's footage once.** It reads the client's Google Drive folder through Google Drive for Desktop and
  keeps a small preview and a contact sheet of every clip in your work folder. Then Claude describes each clip.
  An original is copied to your Mac only when a reel uses it, and never twice. **Nothing is ever written to Google
  Drive.**
- **Write copy** (if there isn't any yet): hooks, multi-slide scripts and captions in the agency's proven
  structure. You approve it before it's used.
- **Pick clips by meaning.** For every slide it shortlists clips that pass the house rules: steady, no zooms or
  push-ins, room for the text, not used recently, no excluded clips. Claude then chooses by eye and keeps two
  alternates.
- **Place the text right the first time.** Every box is checked on the first, middle and last frame of its slide:
  never over a face, at least 90 px from a head, inside Instagram's safe zones (top 269 px, bottom from y 1248,
  65 px sides). When a box fails, it moves the text, re-wraps it or swaps the clip, and tells you what it couldn't fix.
- **Check the reel.** At most 90 s, the slide times from the word counts, and every on-screen word matches the
  approved copy exactly.
- **Show you a board.** Every slide with its text, exactly as the reel will show it. You approve that board; any
  change after your OK needs a new board.
- **Build it.** A FilmCraft project and a checked export (`<Name>_v1.mp4`, then `_v2`; an export is never
  overwritten). For Instagram's Edits app it writes the edit as `timeline.json`. Building straight into Edits is
  coming.
- **Take your notes.** It changes exactly what you named and nothing else. A clip you reject ("not me", "don't use
  this") is excluded for good.

## What's in this repo

| Path | What it is |
|---|---|
| `servers/spm-broll-mcp` | The spm-broll program (macOS, Apple silicon). Claude Code starts it; it holds the rules and does the work. |
| `skills/setup` | `/spm-broll:setup`: checks and finishes the setup on your Mac. |
| `skills/index-client` | `/spm-broll:index-client`: add a client and index their footage. |
| `skills/write-copy` | `/spm-broll:write-copy`: write or tighten a reel's copy. |
| `skills/broll-reel` | `/spm-broll:broll-reel`: make a reel (copy → picks → board → your OK → export). |
| `skills/feedback` | `/spm-broll:feedback`: apply notes to a reel. |
| `.mcp.json`, `.claude-plugin/` | How Claude Code installs and starts it. |
| `LICENSE`, `THIRD_PARTY.md` | The terms you use it under, and the open-source parts it contains. |

## Set up (once, about 15 minutes)
You need a **Mac with Apple silicon** (M1 or newer), **Claude Code**, and access to this repo on GitHub (ask Jorgen).

1. **Let Claude Code reach this private repo.** In Terminal:

       brew install gh          # if you don't have it; Homebrew is at https://brew.sh
       gh auth login            # GitHub.com, HTTPS, log in with the browser
       gh auth setup-git

2. **Install the plugin.** In Claude Code, type:

       /plugin marketplace add jorgenvm/spm-broll-plugin
       /plugin install spm-broll@spm-tools

   Then set your **work folder**: a local folder such as `~/SPM-Broll`, **not** inside Google Drive. Your clients,
   their footage index, reels and exports live there.

       /plugin configure spm-broll@spm-tools

   Then run `/reload-plugins`, or restart Claude Code.

   (From Terminal instead: `claude plugin marketplace add jorgenvm/spm-broll-plugin`, then
   `claude plugin install spm-broll@spm-tools --config work_folder=$HOME/SPM-Broll`.)

3. **Finish the setup.** In Claude Code, type:

       /spm-broll:setup

   Claude checks everything and walks you through what's missing:
   - **ffmpeg:** it offers to run `brew install ffmpeg`.
   - **Google Drive for Desktop:** install it, sign in with the account that sees the clients' folders, and add a
     shortcut to each client's shared folder in your My Drive.
   - **Fonts:** the ones your clients use. Free ones are on Google Fonts. Commercial ones (Advercase, Gotham) need
     your own licence.

## Use it
Talk to Claude normally, or start from a command:

| You want to | Type |
|---|---|
| Add a client / index new footage | `/spm-broll:index-client` |
| Get copy written | `/spm-broll:write-copy` |
| Make a reel | `/spm-broll:broll-reel` (have the client name and the approved copy ready, e.g. a Google Doc link) |
| Change a reel after notes | `/spm-broll:feedback` |
| Check the setup | `/spm-broll:setup` |

A reel always goes: **copy → picks → board → your OK → export.** Claude never builds before you've OK'd the board,
and never changes the approved copy.

Your work folder looks like this:

    ~/SPM-Broll/
      Clients/<Agency>/<Client>/
        client.json, brand.md         the client's look and rules
        _library/                     the footage index: previews, contact sheets, descriptions
        Master Content Folder/        originals of clips a reel used
        Reels/<date> <Reel Name>/     copy.md, picks.json, spec.json, board/, the exports
      fonts/                          optional: fonts you don't want to install system-wide

## Updates

    /plugin marketplace update spm-tools
    /reload-plugins

## If something doesn't work
- **The spm-broll tools are missing in Claude Code:** run `/spm-broll:setup`. It finds out why: work folder not
  set, program not allowed to run, or not an Apple silicon Mac.
- **"no work folder is set" or "the work folder is inside Google Drive":** `/plugin configure spm-broll@spm-tools`
  and pick a local folder, then `/reload-plugins`.
- **A client's footage isn't found:** the shortcut to their shared folder is missing in your My Drive, or Google
  Drive for Desktop isn't running.
- **The first start is slow:** the program unpacks itself once per version (about 10 s). After that it starts in
  about 2 s.
- Anything else: tell Jorgen what Claude said, word for word.

## Rules it keeps
- Never writes to Google Drive, and never copies footage in bulk.
- Never edits the approved copy.
- Never builds a board you haven't OK'd, and never overwrites an export.
- Never covers a face or puts text in Instagram's button areas.
- Never stabilises, zooms or slows down footage to rescue a clip; it picks another.

Use is under `LICENSE`: for the agency's client work only, no sharing or copying, and it ends when your access ends.
