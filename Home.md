# TERA Proxy — User Guide

This is a user-focused guide for the TERA EU Classic tera-proxy and its functional mods.

## Connecting

Upon launching the game with our most up-to-date launcher, you will be greeted with a selection of different servers, as seen below.

[[ https://i.imgur.com/YvauS4K.png | height = 300px ]]

If you've used Tera Toolbox before, you're familiar with this concept, you either pick a proxy relay that has toolbox mods enabled, or directly connect to the server without using any toolbox mods.
- If you wish to play without mods, you pick "Yurian (No Proxy)".
- If you wish to play with mods, you pick a relay closest to your geographical location, for example "Yurian (Europe)".

Note that mods will be disabled by default and you will be required to enable them manually. Details on how to do that are outlined below.

## How to use commands

After connecting to a relay proxy enabled server, you will have access to the mods, and their respective commands. 
Unlike a typical Toolbox, there is no specific chat in which you must type commands in, instead you may type them in any chat.

- Type commands directly in chat with a tilde prefix `~`.
- Example: `~afk` toggles AFKer. Each mod lists its `~` commands below.

## General management commands

- Proxy management:
  - `~proxy enable <mod>` — enable a mod
  - `~proxy disable <mod>` — disable a mod
  - `~proxy enable/disable all` — enable/disable all mods
  - `~mods list` — show currently enabled/disabled mods

Notes:

- `<mod>` must be the exact mod name as listed below (verbatim, not a display/nice name). Examples: `AFKer`, `auto-cutscene`, `mod-loader-prefs`.
- Disabled mods are automatically kept disabled on future logins until re-enabled.<<<
- SP is enabled by default.

## Settings and persistence

- Most mods persist settings automatically when you change them via `~` commands.
- Preferences are saved by the proxy service; you do not need to manage any files.

## Mods

See the dedicated index with descriptions and links to each mod: [Mods index](Proxy-Mods)

Combat
- skill-prediction
- bgqueuer
- party-deaths-notifier-classic
- shinra-meter

QoL
- Auto-Bank
- AFKer
- auto-cutscene
- fps-utils
- justspamf-classic
- simple-vanguard-classic
- mod-loader-prefs

## Credits

Huge thanks to the creators of the original tera proxy for the classic server at <https://github.com/justkeepquiet/tera-proxy-server-classic>

Credits for the creators of original mods will be given at each mod page. Some mods may have been slightly modified to work with EU Classic.
