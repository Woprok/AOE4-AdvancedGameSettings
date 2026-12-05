# AOE4 Simple Diplomacy

A game mode for Age of Empires IV that adds in-game diplomacy. Players can change their relations and send tributes during a match.

It's built for this kind of game: a group of friends teams up against the AI, then turns on each other at the end to decide the winner.

## Features

* **Relations.** In the Diplomacy panel, set any player to **Ally** or **Enemy**.
  * Declaring war is mutual. The other player becomes hostile to you right away.
  * An alliance only forms when both players choose Ally. AI players always mirror your choice.
* **Tributes.** Send food, wood, gold and stone to other players. You need a Market, there is a 30% tax, and you can't send tributes to enemies.
* **Shared vision.** Mutual allies share line of sight. You lose it as soon as the alliance breaks.
* **Starting teams.** The teams set in the lobby are the starting relations.
* **Victory.** Destroy all enemy units and buildings (annihilation). Surrendering or leaving also eliminates a player.
* **Allied victory countdown.** When every surviving player is mutually allied, a 60 second countdown starts:
  * If anyone declares war before it ends, the countdown is cancelled and the game continues.
  * If nobody does, all surviving allies share the victory.

## Project layout

| Path | What it is |
|---|---|
| `Simple Diplomacy.aoe4mod` | Mod project file. Open it in the AoE4 Content Editor. |
| `assets/scar/winconditions/*.rdo` | Game mode definition: lobby options and entry script. Edited in the Content Editor. |
| `assets/scar/gamemodes/ags_standard.scar` | Entry script. It imports `ags_cardinal.scar`. |
| `assets/scar/ags_cardinal.scar` | Imports every module and dispatches game lifecycle events to them. |
| `assets/scar/ags_global_settings.scar` | All settings, plus reading lobby options. |
| `assets/scar/diplomacy/` | Diplomacy panel UI, relation changes, tributes. |
| `assets/scar/conditions/` | Win and loss conditions (surrender, elimination, annihilation, allied victory countdown). |
| `assets/scar/coreconditions/` | Shared helpers for victory and defeat, objectives and notifications. |
| `assets/scar/helpers/` | Blueprints, utility functions and team tracking. |
| `assets/locdb/` | Localized UI text. The English source is `Simple Diplomacy_en.csv`. |

### How modules work

Each `.scar` module calls `Core_RegisterModule("Name")`. The engine then calls any global function named `Name_<Event>` when that event happens, for example `AGS_Diplomacy_OnGameOver`. See the bottom of `ags_cardinal.scar` for the list of events.

## Debugging

Script errors are written to `C:\Users\<you>\Documents\My Games\Age of Empires IV\warnings.log`. More logs are in the `LogFiles` folder next to it.

## Credits and license

This mod is a stripped-down fork of [Advanced Game Settings](https://github.com/Woprok/AOE4-AdvancedGameSettings) by Woprok (Zlatý Bludišťak), which builds on Relic's game mode scripts. It is licensed under GPLv3 (see `LICENSE.md`), like the original.
