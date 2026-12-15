---
name: setup
description: 'Set up spm-broll on this Mac and check it works: Homebrew, ffmpeg, Google Drive for Desktop, the fonts the clients use, the work folder and the spm-broll tools. Use right after installing the plugin, when an spm-broll tool is missing or fails to start, or when asked to check, fix or finish the spm-broll setup.'
---

# setup

Walk the editor through setup on their Mac, one step at a time. Check first, fix only what is missing, and say what
you did. Ask before installing anything. Never write into Google Drive.

## 1. The spm-broll tools
Look for the `spm-broll` MCP tools (e.g. `setup_status`). If they are there, call `setup_status` and skip to step 3
with its answer.

If they are missing, the server didn't start:
1. Find it: `ls ~/.claude/plugins/cache/*/spm-broll/*/servers/spm-broll-mcp 2>/dev/null || find ~/.claude/plugins -name spm-broll-mcp -type f 2>/dev/null`
2. This Mac must have Apple silicon: `uname -m` must say `arm64`. On an Intel Mac, stop: tell the editor the plugin
   only runs on Apple silicon Macs and to tell Jorgen.
3. Make sure it can run: `chmod +x <path>` and `xattr -d com.apple.quarantine <path> 2>/dev/null`.
4. Run it by hand to see the error: `echo '{"jsonrpc":"2.0","id":1,"method":"ping"}' | SPM_BROLL_HOME=~/SPM-Broll <path>`
   (the first start unpacks it, about 10 s). A JSON answer means it works.
5. The work folder must be set: `/plugin` › spm-broll › configure › work folder (a local folder such as
   `~/SPM-Broll`, never inside Google Drive). Then ask the editor to run `/reload-plugins` (or restart Claude Code)
   and check again.

## 2. Homebrew and ffmpeg
- `brew --version`. Missing: the editor installs Homebrew from https://brew.sh (it asks for their Mac password, so
  they paste the command themselves in Terminal).
- `ffmpeg -version` and `ffprobe -version`. Missing: `brew install ffmpeg` (ask first).

## 3. Google Drive for Desktop
- `setup_status` › `drive_root` shows the mount (on a Mac: `~/Library/CloudStorage/GoogleDrive-<their email>`).
- "not found": the editor installs Google Drive for Desktop (https://www.google.com/drive/download/), signs in with
  the account that sees the clients' folders, and leaves it running.
- Each client's shared folder needs a **shortcut in their own My Drive** (Drive in the browser: right-click the
  folder › Organize › Add shortcut › My Drive). The editor does that; never do it for them.
- Several Google accounts signed in: set `drive_root` in `<work folder>/config.json` to the right mount.

## 4. Fonts
`setup_status` › `fonts_missing` lists the fonts the house styles name that aren't installed. Only the fonts this
editor's clients use matter (ask which clients they work on; `client_brief` shows each client's font).
- Free (SIL OFL), from Google Fonts: Plus Jakarta Sans (the "Classic" look), Inter, TikTok Sans, Roboto Condensed
  ("Modern"). The editor downloads and double-clicks to install, or copies the files into `<work folder>/fonts/`.
- Commercial (Advercase, Gotham): the editor needs their own licence. Never download these.
- The file names must match `fonts_missing` (e.g. a static `PlusJakartaSansStatic-Bold.ttf`); if they don't, tell
  Jorgen which file they have.

## 5. Their first client
Ask which client they start with, then use the `index-client` skill. If the client was already set up on another
machine, they still index it here once: each editor has their own index.

## 6. Done
Say what works and what is still missing, in short lines. Then the next step: `/spm-broll:index-client` for a new
client, or `/spm-broll:broll-reel` to make a reel.
