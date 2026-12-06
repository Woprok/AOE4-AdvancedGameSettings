# AOE4 Simple Diplomacy

A game mode for Age of Empires IV: the Standard mode plus in-game diplomacy. Players can make and break alliances and send tributes during a match.

It's built for this kind of game: a group of friends teams up against the AI, then turns on each other at the end to decide the winner.

## Features

* **Standard mode underneath.** The mode loads the game's own Standard mode, so every Standard victory condition works and stays up to date with game patches. In the lobby you can turn on **Conquest** (Landmarks), **Religious** (Sacred Sites), **Wonder** and **Regicide**. Annihilation, Surrender and leaving the game always apply.
* **Relations.** In the Diplomacy panel, set any player to **Ally** or **Enemy**.
  * Declaring war is immediate and mutual.
  * An alliance starts only when both players choose Ally. Choosing Ally sends an offer; the other player gets a message and accepts by choosing Ally too. Computer players accept at once.
  * Choosing Enemy towards someone you are not allied with withdraws your offer, or declines theirs.
  * A gold frame in the panel marks a pending offer, and the tooltips show the current stance.
* **Tributes.** Relic's tribute system (Age II and a Market, 30% tax, no tributes to enemies). Can be turned off in the lobby.
* **Shared vision.** Allies share line of sight. It stops as soon as the alliance breaks.
* **Starting teams.** The teams set in the lobby are the starting relations.
* **Allied victory countdown.** When every surviving player is allied to every other survivor (after Annihilation, Conquest, Regicide, a surrender or a player leaving), a 60 second countdown starts:
  * If anyone declares war before it ends, the countdown is cancelled and the game continues.
  * If nobody does, all survivors share the victory.
  * Wonder and Religious victories are not delayed: the holder and their allies win at once, as in the Standard mode.

## Project layout

| Path | What it is |
|---|---|
| `Simple Diplomacy.aoe4mod` | Mod project file. Open it in the AoE4 Content Editor. |
| `assets/scar/winconditions/ags_game_mode.rdo` | Game mode definition: lobby options and entry script. Edited in the Content Editor (or as XML). |
| `assets/scar/gamemodes/simple_diplomacy.scar` | Entry script. Imports Relic's `gamemodes/standard_mode.scar`, then our files. |
| `assets/scar/simplediplomacy/sd_relations.scar` | Ally / Enemy changes, alliance offers, notifications, shared vision. |
| `assets/scar/simplediplomacy/sd_victory.scar` | Allied victory countdown. Replaces Relic's victory checks. |
| `assets/scar/simplediplomacy/sd_diplomacy_ui.scar` | Adds the Relations column to Relic's Diplomacy panel. |
| `assets/locdb/` | Localized UI text. The English source is `Simple Diplomacy_en.csv`. |

### How it works

Relic's scripts are not copied into the mod. `simple_diplomacy.scar` imports Relic's Standard mode from the game files, then imports our scripts. When the match is set up (`SimpleDiplomacy_OnGameSetup`), every script file has been loaded, and we assign our functions to a few of Relic's global function names, which replaces Relic's versions.

Doing it at setup matters. Simply defining a function with Relic's name in our file did not work in a test match: the game loaded Relic's files after ours, so Relic's version won. We replace only a few functions:

* `Annihilation_CheckVictory`, `Conquest_CheckVictory`, `Regicide_CheckWinner`, `Elimination_CheckVictory`, `Surrender_CheckVictory`: they now start the countdown instead of ending the match.
* `Diplomacy_CreateDataContext`, `Diplomacy_UpdateDataContext`, `Diplomacy_CreateUI`: they add the Relations column. The original versions are kept as `SD_Relic_*` and still run.
* `Diplomacy_ChangeRelation`, `Diplomacy_ChangeRelationNtw`: the Ally / Enemy buttons. Relic still has these hooks but its own panel no longer shows the buttons.

Each script module calls `Core_RegisterModule("Name")`. Relic's core then calls any global function named `Name_<Event>`, for example `SimpleDiplomacy_OnGameOver`.

To replace another Relic function, write it as an `SD_...` function and assign it in the `..._InstallOverrides` function of its file.

After a game patch, check that the replaced functions still exist in the game's `scar/winconditions/*.scar` and `scar/gameplay/diplomacy.scar` with the same names.

## Debugging

Script errors are written to `C:\Users\<you>\Documents\My Games\Age of Empires IV\warnings.log`. More logs are in the `LogFiles` folder next to it.

## Credits and license

This mod started as a fork of [Advanced Game Settings](https://github.com/Woprok/AOE4-AdvancedGameSettings) by Woprok (Zlatý Bludišťak), which builds on Relic's game mode scripts. The Diplomacy panel layout with the Relations column and some lobby option definitions come from it. It is licensed under GPLv3 (see `LICENSE.md`), like the original.
