Experimental skill prediction to reduce perceived latency.

# Notes

* For the time being, all prediction logic is disabled while in PvP (BGs, duels, PK).

# Commands

Use the chat command `sp` (e.g., type in chat: `sp [subcommand]`). Examples below use the default chat command.

* *__help__*
  * Show help summary.
  * Example: `sp`, `sp help`

* *__ping__*
  * Show current ping statistics measured by the mod.
  * Example: `sp ping`

* *__ping [value]__*
  * Auto-tune runtime skill settings for a target ping in milliseconds. Changes apply immediately for the current session only (not saved).
  * Example: `sp ping 160`

* *__debug [skill|loc|abnormal]__*
  * Toggle debug modes. If no type is given, toggles skill debug.
  * Examples: `sp debug`, `sp debug loc`, `sp debug abnormal`

Per-skill prediction toggles:

* *__disable [skillId]__*
  * Disable prediction for a specific numeric skill ID (decimal).
  * Example: `sp disable 110100`

* *__enable [skillId]__*
  * Re-enable prediction for a previously disabled skill ID.
  * Example: `sp enable 110100`

* *__list__*
  * List all disabled skill IDs.
  * Example: `sp list`

* *__clear__*
  * Clear the disabled-skills list.
  * Example: `sp clear`

# Unsupported legacy aliases

The following legacy commands are not supported in this fork and will show an informational message: `info`, `strictdef`, `mount`, `off`, `on`, `config`, `debugloc`, `debugabnorm`.

# Skill IDs

Please refer to [this page](https://github.com/LukasTD/TeraDpsMeterData/tree/268ef437f8edf0842e03ced41923f5ab329d1652/skills) for some reference of skill IDs. If you need assistance, reach out to others on the Tera EU Classic discord.

# Tips

* If skills feel delayed: ensure Windows Defender/Game Mode is off and remove Noctenium Infusion from inventory.
* For unstable WiFi: consider lowering retries and increasing ping interval in settings.
