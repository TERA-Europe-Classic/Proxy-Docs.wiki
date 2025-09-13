# Combat

## bgqueuer

- Queue for multiple or discontinued battlegrounds.
- [Documentation](https://github.com/titandino/bgqueuer)
- Notes (EU Classic): For our version, we implement a simple GUI to allow you to queue more easily. Simply use `~qbg` to open the GUI.
- Visually, the client will say you are only queued for one BG, but in the background, rest assured you are queued for all the ones you selected.

Note: Currently the GUI is bugged. Please use the mod commands to configure the mod.

## party-deaths-notifier-classic

- Notifies you when party members die and who needs a res.
- [Documentation](https://github.com/tera-classic-mods/party-deaths-notifier-classic)
- Notes (EU Classic): To allow for greater PvP integrity, this mod is currently only enabled for PvE.

## skill-prediction-WIP

- Experimental skill prediction to reduce perceived latency.
- Documentation: [[Skill Prediction]]. The original creator is unknown, if you wish to be credited for this, reach out!
- Notes (EU Classic): To allow for greater PvP integrity, this mod is currently only enabled for PvE. This mod is also WIP and under current development.
- Can disable skills via ~sp disable <skillId>
As a reminder you can find skill-ids on the shinra page (see wiki). You can use the ID of any level of the skill.

## shinra-meter

- DPS meter. Enabled by default on this setup.
- Requires the latest Yurian build of Shinra Meter.
- Download: <https://github.com/LukasTD/ShinraMeter/releases>

# QoL

## Auto-Bank

- Auto-merges inventory items into bank/special storage/wardrobe/guild bank when identical items exist.
- Documentation: <https://github.com/tera-classic-mods/auto-bank>
- Notes (EU Classic): Works as documented. Use `~autobank` / `~ab` with storage open.

## AFKer

- Prevents forced logout due to AFK checks.
- [Documentation](https://github.com/TeraProxy/AFKer)
- Notes (EU Classic): This mod may be disabled in the future, server load will be observed.

## auto-cutscene

- Automatically skip cutscenes; can play specific ones.
- [Documentation](https://github.com/seraphinush-gaming/auto-cutscene)

## fps-utils

- Frame-rate/performance helpers and toggles to reduce stutter.
- [Documentation](https://github.com/tera-classic-mods/fps-utils)

Note: Currently the GUI is bugged. Please use the mod commands to configure the mod.

## justspamf-classic

- Automatically presses the interact key (F) when context is available.
- [Documentation](https://github.com/tera-private-mods/JustSpamF)

## simple-vanguard-classic

- Streamlines Vanguard Request turn-ins and rewards.
- [Documentation](https://github.com/KeeningDawn/simple-vanguard-classic)

## mod-loader-prefs

- Manage enable/disable state and persist mod load preferences.
- Commands: `~mods disable [mod]`, `~mods enable [mod]`, `~mods list`
- Examples: `~mods disable justspamf-classic`, `~mods enable justspamf-classic`
- You do not need to interact with this mod directly, using `~proxy load` and `~proxy unload` also interacts with it and ensures your choices are saved.
