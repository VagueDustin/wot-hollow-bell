<div align="center">

<img src="art/hollow-bell-spotted.png" alt="Hollow Bell, chibi with a crown and a red exclamation mark, the mod's spotted icon" width="360">

# Hollow Bell for World of Tanks

**A full voice overhaul that reacts to your battle. 1,088 lines, 52 maps, and a crown she has not earned.**

<a href="https://github.com/VagueDustin/wot-hollow-bell/releases/latest/download/HollowBell-Setup.exe"><img src="art/badges/download-installer.svg" alt="Download the one-click installer"></a>
<a href="https://wgmods.net/8307/"><img src="art/badges/wgmods.svg" alt="Hollow Bell on WGmods, Wargaming's official mod site"></a>
<a href="https://github.com/VagueDustin/wot-hollow-bell/releases/latest"><img src="art/badges/releases.svg" alt="All release files"></a>

World of Tanks 2.4.2.1 · works with XVM and Aslain's modpack · free · `.wotmod`

</div>

---

## Not just another voice pack

Most crew voice mods re-record the game's built-in callouts, and that's where they stop: the same ~55 events every voice gets. Hollow Bell voices all of those too, then keeps going. A small script watches your battle and gives her **over 600 lines of her own** for moments the game has no voice line for: the map you loaded into, the tank you brought, being bottom tier, every thousand damage up to 10k, tanking double your health, being alone against five, drowning, getting shot by your own team, a comeback, a losing streak, and one kill away from a medal. She even keeps her voice when you drive a tank with a special commander.

Hollow Bell is from *Factions of Fate*, a board game by VagueDustin.

## Hear her

Press **Play** and the clip opens in your browser.

| What's happening | Hollow Bell | Listen |
|---|---|---|
| Bottom tier at the countdown | "Bottom tier. Stay close to me." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/bottom-tier.mp3"><img src="art/badges/play.svg" alt="Play: bottom-tier"></a> |
| Loading into Prokhorovka | "Prokhorovka. Every bush has a TD in it. Assume so." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/prokhorovka.mp3"><img src="art/badges/play.svg" alt="Play: prokhorovka"></a> |
| Loading into Mines | "Mines. King of the hill, for about ninety seconds." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/mines.mp3"><img src="art/badges/play.svg" alt="Play: mines"></a> |
| Spawning in a KV-2 | "KV-2. Derp gun loaded. Pray." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/kv2.mp3"><img src="art/badges/play.svg" alt="Play: kv2"></a> |
| Spawning in a BZ-176 | "BZ-176. Everyone's going to report us." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/bz176.mp3"><img src="art/badges/play.svg" alt="Play: bz176"></a> |
| Last tank alive against five | "Kolobanov setup. *(whispers)* No pressure." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/kolobanov.mp3"><img src="art/badges/play.svg" alt="Play: kolobanov"></a> |
| You drive into the lake | "Glub glub. *(sighs)* Lovely." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/drowned.mp3"><img src="art/badges/play.svg" alt="Play: drowned"></a> |
| An ally shoots you | "That was a blue tank. Report button exists." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/friendly-fire.mp3"><img src="art/badges/play.svg" alt="Play: friendly-fire"></a> |
| You win from 3+ tanks down | "Comeback win. They'll be salty." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/comeback.mp3"><img src="art/badges/play.svg" alt="Play: comeback"></a> |
| Your third loss in a row | "Three losses. Want to go get a snack?" | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/loss-streak.mp3"><img src="art/badges/play.svg" alt="Play: loss-streak"></a> |
| Nine kills, one short of Pool's Medal | "Nine! *(breathless)* Darling, one more. Pool's!" | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/pools-push.mp3"><img src="art/badges/play.svg" alt="Play: pools-push"></a> |
| You pass 10,000 damage | "Ten thousand damage! *(laughs)* Darling, you monster!" | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/damage-10k.mp3"><img src="art/badges/play.svg" alt="Play: damage-10k"></a> |
| You earn Ace Tanker | "Ace Tanker! *(sweetly)* I'll pretend I'm not impressed. I am." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/ace.mp3"><img src="art/badges/play.svg" alt="Play: ace"></a> |
| You log in to the garage | "There you are. I was getting bored." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/greeting.mp3"><img src="art/badges/play.svg" alt="Play: greeting"></a> |

And a few more from the 1,088:

> **Spotted:** "Spotted! *(mischievously)* Everyone's looking at me."<br>
> **Ricochet:** "Ricochet! You shot the sky. How romantic."<br>
> **Fire:** "Fire! Credits are burning too."<br>
> **Serene Coast:** "Serene Coast. Nice beach. Shame about us."<br>
> **Low health:** "Low health. Stop peeking."<br>
> **Victory:** "We won. *(laughs)* Rigged in our favor for once."

Every map has 6 intros, 12 famous tanks have their own, and every situation has several takes, so she rarely repeats herself. See [when her lines play](#when-her-lines-play) for the full list.

---

## What's inside

Two separate `.wotmod` files, and they work independently. **The crew voice works on its own.** You only need the Spotted file if you also want the spotted chime, line and icon. You can also install Spotted by itself to get those with any other crew voice.

| Mod | What it does |
|---|---|
| **Crew voice**<br><sub>`vaguedustin.hollowbell_voice_1.2.0.wotmod`, about 44 MB</sub> | Adds **Hollow Bell** to Settings > Sound > voice messages. It's an extra choice and replaces nothing, so you can switch back to the stock crew any time. Includes the script for map intros and situational lines. |
| **Spotted**<br><sub>`vaguedustin.hollowbell_sixthsense_1.2.0.wotmod`, about 1 MB</sub> | When you're spotted, a bell chime plays instantly and Bell says so, and the light bulb icon becomes the sticker at the top of this page. Works with whatever crew voice you use. |

- **All 55 stock crew events** voiced: shots, penetrations, ricochets, non-pens, module and crew damage, fires, kills, ammo rack, base capture and the rest. A selectable voice has to cover every event or the missing ones go silent, so none are skipped.
- **Several takes per event**, shuffled so you don't hear the same line twice in a row.
- **Map intros for 52 maps** during the countdown, including the 2024 reworks and Grand Battle maps, plus a generic line for any map added after this release.
- **Situational lines** for first blood, rams, fire kills, long-range and higher-tier kills, damage milestones up to 10k, damage blocked, spotting assist, top or bottom tier, arty in the match, steamrolls, Kolobanov setups, odd deaths, friendly fire, base captures, two minutes left, tank intros, comebacks, Ace and First Class, medals, win and loss streaks, and a garage greeting.
- **She cheers you on.** One kill short of Top Gun, Radley-Walters or Pool's Medal, she lets you know, and she gets properly excited when you're having a great game.
- **She waits her turn.** Her lines go through the game's own voice queue, so she doesn't talk over herself in a busy fight, and a line that's no longer relevant is dropped.
- **Callouts first, flavour second.** Most lines tell you what happened. About a third lean on WoT memes, and the bounces, non-pens and deaths are coy and personal.
- **She outranks special commanders.** Pick her once and she stays your voice in every tank.
- **The in-game voice volume slider works**, because she uses the game's crew voice channel.

---

## Install

### One-click installer (recommended)

1. Download **[HollowBell-Setup.exe](https://github.com/VagueDustin/wot-hollow-bell/releases/latest/download/HollowBell-Setup.exe)**.
2. Run it. It finds World of Tanks on its own: Steam libraries, Wargaming Game Center, the installed-programs list, a client that's running right now, and the usual `C:\Games` folders. If you have more than one copy, the one you played most recently is ticked.
3. Check the list, press **Install**, and confirm the folder it shows you (`...\mods\<game version>`). Nothing is written until you say yes.
4. Start the game and pick **Hollow Bell** under Settings > Sound > voice messages.

Not found? Press **Add folder...** and pick the folder that has `WorldOfTanks.exe` (for Steam, `World of Tanks` or the region folder inside it both work). The same window has **Uninstall**, and you can untick "spotted callout and icon" if you only want the voice.

> [!NOTE]
> The installer isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info > Run anyway**. It only copies two `.wotmod` files into your game's `mods` folder.

The installer checks for a newer version when it opens, and the mod does too when you reach the garage, so you'll see a notice when an update is out. After a game patch, run the installer again: it reads the new version from the game and installs into the right folder.

### From WGmods

Hollow Bell is approved on **[WGmods](https://wgmods.net/8307/)**, Wargaming's official mod site, so you can also get it there.

<details>
<summary><b>Manual install</b></summary>

1. Download both `.wotmod` files from the [latest release](https://github.com/VagueDustin/wot-hollow-bell/releases/latest).
2. Find your game folder:
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\World of Tanks\na` (or `eu`, `asia`)
   - **Wargaming Game Center:** usually `C:\Games\World_of_Tanks_NA` (or `_EU`, `_ASIA`)
3. Copy the files into `mods\<game version>\`, for example `mods\2.4.2.1\`. Use the highest-numbered folder; older ones are leftovers from earlier patches.
4. Start the game.

```
World of Tanks\na\
  mods\
    2.4.2.1\
      vaguedustin.hollowbell_voice_1.2.0.wotmod
      vaguedustin.hollowbell_sixthsense_1.2.0.wotmod
```

> [!IMPORTANT]
> Every game patch changes the version folder. After a patch, move the files into the new `mods\<version>\` folder, or grab a newer release if the patch changed sound banks.

</details>

### Uninstall

Run the installer and press **Uninstall**, or delete the two `vaguedustin.hollowbell_*.wotmod` files from `mods\<version>\`. If Hollow Bell was your selected voice, the game falls back to the standard crew.

---

## Using it in game

1. Open **Settings > Sound**.
2. Under **voice messages**, pick **Hollow Bell**.
3. Play a battle. You'll hear her map intro during the countdown.

With Hollow Bell selected she also stays your voice in tanks with special commanders (event crews, crew skins with their own voice), which would normally swap in their own voice. Pick any other voice and special commanders work as usual.

The spotted mod needs no setting: it plays on every sixth sense trigger whatever voice you use, and the icon is always replaced. Map and situational lines only play while Hollow Bell is your crew voice.

### When her lines play

Most situational lines play once per battle. In battle they join the game's voice queue with the stock callouts and wait for whatever is already playing. Urgent ones (two minutes, base capture, Kolobanov) jump ahead, and a line that waits too long is dropped.

<details>
<summary><b>Every situation and what triggers it</b></summary>

| Event | Trigger | Limit |
|---|---|---|
| `bell_map_<map>` | about 2 s into the pre-battle countdown | once per battle |
| `bell_tier_top`, `bell_tier_bottom` | countdown, when you're top or bottom tier (not in single-tier battles) | once |
| `bell_arty_in_match` | countdown, only when the battle has artillery | once |
| `bell_tank_<tank>` | countdown, in one of 12 famous tanks (KV-2, Type 5, Maus, Bat.-Chat., Obj. 268, FV4005, FV215b 183, Jg.Pz. E 100, Chrysler K, BZ-176, T95, Grille 15) | once |
| `bell_first_blood` | your kill is the first of the battle | once |
| `bell_kill_ram`, `bell_kill_fire` | you kill by ramming or by fire | once each |
| `bell_arty_killed` | you kill an SPG | once |
| `bell_kill_higher_tier` | you kill a higher-tier tank | once |
| `bell_kill_long_range` | you kill a tank 400 m or more away | once |
| `bell_kills_3` | your third kill | once |
| `bell_kills_5`, `bell_kills_7`, `bell_kills_9` | one kill short of Top Gun, Radley-Walters and Pool's Medal | once each |
| `bell_damage_1k`, `bell_damage_3k` to `bell_damage_10k`, `bell_damage_own_hp` | your damage passes 1,000, then every 1,000 from 3,000 to 10,000, or your own tank's health (a big jump calls only the highest) | once each |
| `bell_blocked_half`, `bell_blocked_hp`, `bell_blocked_double` | damage blocked by your armor passes half, all, or double your tank's health | once each |
| `bell_assist_1k`, `bell_assist_2k`, `bell_assist_3k`, `bell_assist_5k` | damage from your spotting and tracking passes that total | once each |
| `bell_steamroll`, `bell_steamrolled` | your team is 7 or more tanks ahead, or behind | once each |
| `bell_kolobanov` | you are the last tank on your team against five or more | once |
| `bell_last_alive` | you are the last tank on your team against fewer than five | once |
| `bell_last_enemy` | one enemy left | once |
| `bell_low_hp` | your health drops to 25 % or less | once |
| `bell_friendly_fire` | an ally damages you | once |
| `bell_base_enemy_capping`, `bell_base_we_capping` | a base capture starts, ours or theirs | once each |
| `bell_two_minutes` | two minutes left on the clock | once |
| `bell_death_drowned`, `bell_death_overturn`, `bell_death_fall` | you drown, flip over, or fall off the map | once |
| `bell_victory`, `bell_defeat`, `bell_draw`, `bell_comeback` | the battle ends; comeback when you won after being 3 or more tanks down | once |
| `bell_ace`, `bell_first_class` | Ace Tanker or First Class at the end | once |
| `bell_medal_kolobanov`, `bell_medal_pool`, `bell_medal_radley`, `bell_medal_high_caliber`, `bell_medal_top_gun` | you earn that medal | once each |
| `bell_streak_win3`, `bell_streak_loss3` | three wins or three losses in a row this session, said when you're back in the garage | once per streak |
| `bell_greeting` | first time you reach the garage | once per session |

End-of-battle lines and medals need you to stay in the battle until the results screen. Ammo rack kills can't be told apart from normal kills. Damage, blocked and assist totals come from the game's own battle stats, so they match your results screen.

</details>

---

## Compatibility

- **Tested on** World of Tanks 2.4.2.1 (NA, Steam client) with **Aslain's modpack and XVM** installed.
- **Other voice mods:** fine. Each selectable voice adds its own entry to the voice list.
- **Other sixth sense sound mods:** the spotted mod remaps the `lightbulb`, `lightbulb_02` and `artillery_lightbulb` events. If another mod remaps the same events, only one wins, so keep one.
- **Other sixth sense icon mods:** anything else that ships `gui/flash/sixthSense.swf` conflicts with the icon. Keep one.
- **XVM:** XVM's `battle.xc` `sixthSense` block (offset, alpha, scale) still applies to the new icon. Set `"scale"` below 1 if you find her too big.
- **Lesta / Mir Tankov:** not tested.

## FAQ

**Hollow Bell isn't in the voice list.**
The voice `.wotmod` isn't in the folder the running game reads. Check that it's in the highest `mods\<version>\` folder of the install you actually launch. Steam and Wargaming Game Center installs are separate folders.

**I hear the stock bulb sound, not Bell.**
The spotted `.wotmod` is missing, or another mod remaps the same sound events. Check for other sixth sense mods.

**No map intro.**
Intros only play while Hollow Bell is your crew voice, and only if you load in before the countdown ends. Event and fun modes have no map intro.

---

## Credits and license

- **Hollow Bell** is a character from *Factions of Fate*, a board game by VagueDustin. Character, voice lines, voice design and the spotted sticker are © VagueDustin. **All rights reserved**: no redistribution or reuse without permission.
- Sound banks built with [Audiokinetic Wwise](https://www.audiokinetic.com).
- *World of Tanks* is a trademark of Wargaming. This is an unofficial fan mod, not made, endorsed or supported by Wargaming. It changes sound and interface files only and gives no gameplay advantage beyond what the stock sixth sense already shows.

<div align="center"><sub>Provided by VagueDustin Enterprises™.</sub></div>
