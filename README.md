<div align="center">

<img src="art/hollow-bell-spotted.png" alt="Hollow Bell, chibi with a crown and a red exclamation mark, the mod's spotted icon" width="360">

# Hollow Bell for World of Tanks

**A selectable crew voice, a spotted callout and a spotted icon, all Hollow Bell from Factions of Fate.**

<a href="https://github.com/VagueDustin/wot-hollow-bell/releases/latest/download/HollowBell-Setup.exe"><img src="https://img.shields.io/badge/Download-one--click%20installer-c9a227?style=for-the-badge&logo=windows&logoColor=white" alt="Download the one-click installer"></a>
<a href="https://github.com/VagueDustin/wot-hollow-bell/releases/latest"><img src="https://img.shields.io/badge/Releases-.wotmod%20files-1b2a4a?style=for-the-badge&logo=github&logoColor=white" alt="All release files"></a>
<a href="#install"><img src="https://img.shields.io/badge/Install-guide-1b2a4a?style=for-the-badge" alt="Install guide"></a>
<a href="#whats-inside"><img src="https://img.shields.io/badge/Features-what%27s%20inside-1b2a4a?style=for-the-badge" alt="Features"></a>

<a href="https://github.com/VagueDustin/wot-hollow-bell/releases/latest"><img src="https://img.shields.io/github/v/release/VagueDustin/wot-hollow-bell?style=flat-square&color=c9a227&label=release" alt="Latest release"></a>
<a href="https://github.com/VagueDustin/wot-hollow-bell/releases"><img src="https://img.shields.io/github/downloads/VagueDustin/wot-hollow-bell/total?style=flat-square&color=1b2a4a" alt="Downloads"></a>
<img src="https://img.shields.io/badge/World%20of%20Tanks-2.4.2.1-c9a227?style=flat-square" alt="World of Tanks 2.4.2.1">
<img src="https://img.shields.io/badge/tested%20on-NA%20Steam%20client-1b2a4a?style=flat-square" alt="Tested on the NA Steam client">
<img src="https://img.shields.io/badge/format-.wotmod-1b2a4a?style=flat-square" alt=".wotmod">
<img src="https://img.shields.io/badge/voice%20lines-621-c9a227?style=flat-square" alt="621 voice lines">
<img src="https://img.shields.io/badge/maps-52-c9a227?style=flat-square" alt="52 maps">
<img src="https://img.shields.io/badge/XVM%20%2F%20Aslain-compatible-2e7d32?style=flat-square" alt="Works with XVM and Aslain's modpack">
<img src="https://img.shields.io/badge/license-all%20rights%20reserved-8b0000?style=flat-square" alt="All rights reserved">

Provided by VagueDustin Enterprises™.

</div>

---

## Contents

- [What's inside](#whats-inside)
- [Install](#install)
- [Using it in game](#using-it-in-game)
- [What she says](#what-she-says)
- [Compatibility](#compatibility)
- [Uninstall](#uninstall)
- [FAQ](#faq)
- [Credits and license](#credits-and-license)

---

## What's inside

Two independent `.wotmod` files. Install one or both.

| Mod | File | What it does |
|---|---|---|
| **Crew voice** | `vaguedustin.hollowbell_voice_1.0.0.wotmod` (about 24 MB) | Adds **Hollow Bell** to Settings > Sound > voice messages. It is an extra choice and replaces nothing, so you can switch back to the stock crew at any time. Includes a small script that adds map intros and situational lines (below). |
| **Spotted** | `vaguedustin.hollowbell_sixthsense_1.0.0.wotmod` (about 0.8 MB) | When you are spotted, Bell says so (with a small bell chime), and the light bulb icon becomes the sticker at the top of this page. Works with whatever crew voice you use. |

Highlights:

- **All 55 stock crew events** voiced: shots, penetrations, ricochets, non-pens, module and crew damage, fires, kills, ammo rack, base capture, and the rest. A selectable voice has to cover every event or the missing ones go silent, so none are skipped.
- **Several takes per event**, shuffled with "avoid repeating", so you do not hear the same line twice in a row.
- **Map intros for 52 maps** during the countdown (3 lines each), including the 2024 reworks, Grand Battle maps, and a generic line for any map added after this release.
- **Situational lines**: first blood, killing an arty, 3 and 5 kills, last ally alive, last enemy left, low health (25 %), victory, defeat and draw.
- **Callouts first, flavour second.** Most lines tell you what happened. About a third lean on WoT memes and the bounces, non-pens and deaths are coy and personal.
- Voice routed through the game's crew voice bus, so the in-game **voice volume slider works**.

---

## Install

### One-click installer (recommended)

1. Download **[HollowBell-Setup.exe](https://github.com/VagueDustin/wot-hollow-bell/releases/latest/download/HollowBell-Setup.exe)**.
2. Run it. It finds World of Tanks on its own: Steam libraries, Wargaming Game Center, the installed-programs list, a client that is running right now, and the usual `C:\Games` folders. If you have more than one copy, the one you played most recently is ticked.
3. Check the list, press **Install**, and confirm the folder it shows you (`...\mods\<game version>`). Nothing is written until you say yes.
4. Start the game and pick **Hollow Bell** under Settings > Sound > voice messages.

Not found? Press **Add folder...** and pick the folder that has `WorldOfTanks.exe` (for Steam, `World of Tanks` or the region folder inside it both work). The same window has **Uninstall**, and untick "spotted callout and icon" if you only want the voice.

> [!NOTE]
> The installer is not code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info > Run anyway**. It only copies two `.wotmod` files into your game's `mods` folder.

After a game patch, just run the installer again: it reads the new version from the game and installs into the right folder.

### Manual install

1. Download both `.wotmod` files from the [latest release](https://github.com/VagueDustin/wot-hollow-bell/releases/latest).
2. Find your game folder:
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\World of Tanks\na` (or `eu`, `asia`)
   - **Wargaming Game Center:** usually `C:\Games\World_of_Tanks_NA` (or `_EU`, `_ASIA`)
3. Copy the files into `mods\<game version>\`, for example `mods\2.4.2.1\`. Use the highest-numbered folder; old ones are leftovers from earlier patches.
4. Start the game.

```
World of Tanks\na\
  mods\
    2.4.2.1\
      vaguedustin.hollowbell_voice_1.0.0.wotmod
      vaguedustin.hollowbell_sixthsense_1.0.0.wotmod
```

> [!IMPORTANT]
> Every game patch changes the version folder. After a patch, move the files into the new `mods\<version>\` folder (or grab a newer release if the patch changed sound banks).

---

## Using it in game

1. **Settings > Sound**.
2. Under **voice messages**, pick **Hollow Bell**.
3. Play a battle. You should hear her map intro during the countdown.

The spotted mod needs no setting: it plays on every sixth sense trigger whatever voice is selected, and the icon is always replaced. The map and situational lines only play while Hollow Bell is the selected crew voice.

---

## What she says

A few examples, picked at random:

| When | Line |
|---|---|
| Spotted | "Spotted! *(mischievously)* Everyone's looking at me." |
| Ricochet | "Ricochet! You shot the sky. How romantic." |
| Fire | "Fire! Credits are burning too." |
| Countdown on Prokhorovka | "Prokhorovka. Bushes, a railway, and very patient tank destroyers." |
| Countdown on Serene Coast | "Serene Coast. Nice beach. Shame about us." |
| First kill of the battle | "First kill of the battle. Nice opener." |
| Low health | "Low health. Stop peeking." |
| Victory | "We won. *(laughs)* Rigged in our favor for once." |

She has 621 lines in total, several takes for every event.

### When the situational lines play

| Event | Trigger | Limit |
|---|---|---|
| `bell_map_<map>` | about 2 s into the pre-battle countdown | once per battle |
| `bell_first_blood` | your kill is the first of the battle | once |
| `bell_arty_killed` | you kill an SPG | once |
| `bell_kills_3`, `bell_kills_5` | your third and fifth kills | once each |
| `bell_last_alive` | you are the last tank on your team | once |
| `bell_last_enemy` | one enemy left | once |
| `bell_low_hp` | your health drops to 25 % or less | once |
| `bell_victory`, `bell_defeat`, `bell_draw` | the battle ends | once |

Kill lines wait about 2.3 s so the stock kill callout finishes first. Lines are spaced 4.5 s apart, and a line that would play more than 6 s late is dropped rather than played out of context.

---

## Compatibility

- **Tested on** World of Tanks 2.4.2.1 (NA, Steam client) with **Aslain's modpack and XVM** installed.
- **Other voice mods**: fine. Each selectable voice adds its own entry to the voice list.
- **Other sixth sense sound mods**: the spotted mod remaps the `lightbulb`, `lightbulb_02` and `artillery_lightbulb` events. If another mod remaps the same events, only one wins. Keep one.
- **Other sixth sense icon mods**: anything else that ships `gui/flash/sixthSense.swf` conflicts with the icon. Keep one.
- **XVM**: XVM's `battle.xc` `sixthSense` block (offset, alpha, scale) still applies to the new icon. Set `"scale"` below 1 if you find her too big.
- **Lesta / Mir Tankov**: not tested.

---

## Uninstall

Run the installer and press **Uninstall**, or delete the two `vaguedustin.hollowbell_*.wotmod` files from `mods\<version>\`. If Hollow Bell was your selected voice, the game falls back to the standard crew.

---

## FAQ

**Hollow Bell is not in the voice list.**
The voice `.wotmod` is not in the folder the running game reads. Check that it is in the highest `mods\<version>\` folder of the install you actually launch (Steam and Wargaming Game Center installs are separate folders).

**I hear the stock bulb sound, not Bell.**
The spotted `.wotmod` is missing, or another mod remaps the same sound events. Check for other sixth sense mods.

**No map intro.**
Intros play only while Hollow Bell is the selected crew voice, and only if you load in before the countdown ends. Event and fun modes have no map intro.

---

## Credits and license

- **Hollow Bell** is a character from *Factions of Fate*, a board game by VagueDustin. Character, voice lines, voice design and the spotted sticker are © VagueDustin. **All rights reserved**: no redistribution or reuse without permission.
- Sound banks built with [Audiokinetic Wwise](https://www.audiokinetic.com).
- *World of Tanks* is a trademark of Wargaming. This is an unofficial fan mod, not made, endorsed or supported by Wargaming. It changes sound and interface files only and gives no gameplay advantage beyond what the stock sixth sense already shows.
