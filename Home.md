# TERA Proxy — User Guide

This is a user-focused guide for the hosted proxy and its functional mods.

- This page focuses on in-game usage. You will connect to the proxy; there is no local setup and you will not access any files.

## How to use commands

- Type commands directly in chat with a tilde prefix `~`.
- Example: `~afk` toggles AFKer. Each mod lists its `~` commands below.

## General management commands

- Proxy management:
  - `~proxy load <mod>` — load a mod
  - `~proxy unload <mod>` — unload a mod
  - `~mods list` — show currently disabled mods

Notes:
- `<mod>` must be the exact mod name as listed below (verbatim, not a display/nice name). Examples: `AFKer`, `auto-cutscene`, `mod-loader-prefs`.
- Disabled mods are automatically kept disabled on future logins until re-enabled.

## Settings and persistence

- Most mods persist settings automatically when you change them via `~` commands.
- Preferences are saved by the proxy service; you do not need to manage any files.

## Installed mods overview

Each mod below links to a page with commands, settings, and notes. Only functional user-facing mods are listed.

- AFKer — Prevents AFK logout. See: [AFKer](mods/AFKer.md)
- Auto-Bank — Auto-merges items to bank/wardrobe/guild bank. See: [Auto-Bank](mods/Auto-Bank.md)
- auto-cutscene — Auto-skip cutscenes. See: [auto-cutscene](mods/auto-cutscene.md)
- badgui-fix — Fix admincommand action to use built-in browser. See: [badgui-fix](mods/badgui-fix.md)
- bgqueuer — Queue for multiple/discontinued battlegrounds. See: [bgqueuer](mods/bgqueuer.md)
- bugfix (Classic) — Fix selected client bugs. See: [bugfix](mods/bugfix.md)
- fps-utils — FPS toolbox with GUI. See: [fps-utils](mods/fps-utils.md)
- party-deaths-notifier-classic — Beams on dead party members. See: [party-deaths-notifier-classic](mods/party-deaths-notifier-classic.md)
- skill-prediction-WIP — Client-side skill simulation. See: [skill-prediction-WIP](mods/skill-prediction-WIP.md)
- justspamf-classic — Auto-click certain dialog buttons. See: [justspamf-classic](mods/justspamf-classic.md)
- simple-vanguard-classic — Auto vanguard quest accepts/completions. See: [simple-vanguard-classic](mods/simple-vanguard-classic.md)
- mod-loader-prefs — Persist and enforce enabled/disabled mods. See: [mod-loader-prefs](mods/mod-loader-prefs.md)
