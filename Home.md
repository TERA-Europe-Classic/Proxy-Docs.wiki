# TERA Proxy — User Guide

This is a user-focused guide for the TERA EU Classic tera-proxy and its functional mods.

## Connecting

Upon launching the game with our most up-to-date launcher, you will be greeted with a selection of different servers, as seen below.

![Server selection screenshot](TODO-add-screenshot.png)

If you've used Tera Toolbox before, you're familiar with this concept, but each one of these servers in the selection is not a different server, meaning you will still play with your friends under the same server. As seen above, there is the default server that does not use a proxy, and various other servers for each specific region. If you wish to use proxy mods, you must connect to one of the region-specific proxy servers. I suggest connecting to the one closest to you geographically.

## How to use commands

After connecting to a relay proxy enabled server, you will have access to the mods, and their respective commands. Unlike Toolbox, there is no specific chat in which you type commands in, you may type them in any chat, as below:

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

## Mods

See the dedicated index with descriptions and links to each mod:

[Open the Mods index →](Proxy Mods.md)

## Credits

Huge thanks to the creators of the original tera proxy for the classic server at <https://github.com/justkeepquiet/tera-proxy-server-classic>

Credits for the creators of original mods will be given at each mod page. Some mods may have been slightly modified to work with EU Classic.
