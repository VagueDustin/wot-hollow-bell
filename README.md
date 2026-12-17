<div align="center">

<img src="art/promo/cover.jpg" alt="Hollow Bell: full voice overhaul. She sits on a red throne in a white coat and a gold crown, a bell at her collar." width="100%">

# Hollow Bell for World of Tanks

**A full voice overhaul that reacts to your battle. 2,262 lines, 52 maps, the 200 most played tanks, and a crown she has not earned.**

<a href="https://github.com/VagueDustin/wot-hollow-bell/releases/latest/download/HollowBell-Setup.exe"><img src="art/badges/download-installer.svg" alt="Download the one-click installer"></a>
<a href="https://wgmods.net/8307/"><img src="art/badges/wgmods.svg" alt="Hollow Bell on WGmods, Wargaming's official mod site"></a>
<a href="https://github.com/VagueDustin/wot-hollow-bell/releases/latest"><img src="art/badges/releases.svg" alt="All release files"></a>

World of Tanks 2.4.2.2 · works with XVM and Aslain's modpack · optional subtitles · free · `.wotmod`

</div>

---

## Not just another voice pack

Most crew voice mods re-record the game's built-in callouts, and that's where they stop: the same ~55 events every voice gets. Hollow Bell voices all of those too, then keeps going. A small script watches your battle and gives her **over 1,800 lines of her own** for moments the game has no voice line for: the map you loaded into, the tank you brought, being bottom tier, every thousand damage up to 10k, tanking double your health, being alone against five, drowning, getting shot by your own team, a comeback, a losing streak, and one kill away from a medal. She even keeps her voice when you drive a tank with a special commander.

And since 1.4: **she knows the 200 most played tanks.** Drive one and she has an intro for it during the countdown. Destroy one and she has a word about that tank by name.

Hollow Bell is from *Factions of Fate*, my board game.

<table>
<tr>
<td width="50%"><img src="art/promo/reacts.jpg" alt="She reacts to your battle: Kolobanov setups, drowning, friendly fire, comebacks, losing streaks, two minutes left"></td>
<td width="50%"><img src="art/promo/map.jpg" alt="She knows the map: 52 maps with 6 intros each, played during the countdown"></td>
</tr>
<tr>
<td width="50%"><img src="art/promo/tanks-medals.jpg" alt="The tank you brought and the medal you earned: the 200 most played tanks each get an intro and a kill line, and she chases medals with you"></td>
<td width="50%"><img src="art/promo/keeps-score.jpg" alt="She keeps score and she cheers: damage, blocked damage, assist, tier and kill milestones"></td>
</tr>
</table>

## New in 1.4

- **The 200 most played tanks** (NA, December 2026). Each one has three countdown intros and three kill lines, written around its reputation and its memes: 1,170 new lines. See [The tanks she knows](#the-tanks-she-knows).
- **A cleaner voice.** Her android filter added a faint crackle to every line. It's gone, and she sounds the same otherwise.
- **1.4.1:** she stays quiet when voice notifications are off. Before, her own lines could still play with voices switched off or the voice volume at zero.
- **1.4.2:** fixed popping in her voice. Her android filter made a faint click pair every few seconds, easiest to hear on long notes. It's gone, and she sounds the same otherwise.
- **1.4.3:** she no longer starts a line after you mute her. Before, if you turned voice notifications off or the voice volume to zero while one of her lines was waiting its turn, that line could still play.
- **1.4.4:** updated for World of Tanks 2.4.2.2.

## New in 1.3

- **Subtitles**, an optional third file. Every line she says in battle appears on screen as she says it, with one of nine expressions to match. See [Subtitles](#subtitles).
- **A settings page in the Mod Menu.** Switch whole groups of her lines on or off, and move or resize the subtitles with a live preview. See [Settings](#settings).
- **A 2,000 damage line**, so she now calls every 1,000 from 1,000 to 10,000.
- **Ace Tanker, First Class and medal lines now play.** The battle used to close before she could say them, so she saves them for the moment you're back in the garage.
- **Garage lines wait for the garage.** Her greeting and streak remarks no longer play over the loading screen, and leaving a battle early resets the streak count.
- **The installer survives Aslain's Mod Manager.** Its clean install used to wipe Hollow Bell on every mod update. See [Using Aslain's Mod Manager?](#using-aslains-mod-manager).
- **1.3.1:** fixes a rare bug where the garage could stay stuck on the battle map after a match.

## Hear her

Press **Play** and the clip opens in your browser.

| What's happening | Hollow Bell | Listen |
|---|---|---|
| Bottom tier at the countdown | "Bottom tier. Stay close to me." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/bottom-tier.mp3"><img src="art/badges/play.svg" alt="Play: bottom-tier"></a> |
| Loading into Prokhorovka | "Prokhorovka. Every bush has a TD in it. Assume so." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/prokhorovka.mp3"><img src="art/badges/play.svg" alt="Play: prokhorovka"></a> |
| Loading into Mines | "Mines. King of the hill, for about ninety seconds." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/mines.mp3"><img src="art/badges/play.svg" alt="Play: mines"></a> |
| Spawning in a KV-2 | "KV-2. Derp gun loaded. Pray." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/kv2.mp3"><img src="art/badges/play.svg" alt="Play: kv2"></a> |
| Spawning in a Kampfpanzer 67 | "Kampfpanzer Sixty-seven. The most played tank around. How original." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/kpz67.mp3"><img src="art/badges/play.svg" alt="Play: kpz67"></a> |
| You destroy a Kampfpanzer 67 | "Got the Sixty-seven. Everyone owns one. Now one fewer." | <a href="https://vaguedustin.github.io/wot-hollow-bell/samples/killed-kpz67.mp3"><img src="art/badges/play.svg" alt="Play: killed-kpz67"></a> |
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

And a few more from the 2,262:

> **Spotted:** "Spotted! *(mischievously)* Everyone's looking at me."<br>
> **Ricochet:** "Ricochet! You shot the sky. How romantic."<br>
> **Fire:** "Fire! Credits are burning too."<br>
> **Serene Coast:** "Serene Coast. Nice beach. Shame about us."<br>
> **Low health:** "Low health. Stop peeking."<br>
> **Victory:** "We won. *(laughs)* Rigged in our favor for once."

Every map has 6 intros, each of the 200 tanks has 3 intros and 3 kill lines, and every situation has several takes, so she rarely repeats herself. See [when her lines play](#when-her-lines-play) for the full list.

---

## What's inside

Three separate `.wotmod` files. **The crew voice works on its own.** Add the Spotted file if you also want the spotted chime, line and icon, and the Subtitles file if you want her lines on screen. Spotted also works by itself with any other crew voice; Subtitles needs the crew voice.

| Mod | What it does |
|---|---|
| **Crew voice**<br><sub>`vaguedustin.hollowbell_voice_1.4.4.wotmod`, about 100 MB</sub> | Adds **Hollow Bell** to Settings > Sound > voice messages. It's an extra choice and replaces nothing, so you can switch back to the stock crew any time. Includes the script for map intros and situational lines. |
| **Spotted**<br><sub>`vaguedustin.hollowbell_sixthsense_1.4.4.wotmod`, about 1 MB</sub> | When you're spotted, a bell chime plays instantly and Bell says so, and the light bulb icon becomes Hollow Bell herself. Works with whatever crew voice you use. |
| **Subtitles**<br><sub>`vaguedustin.hollowbell_subtitles_1.4.4.wotmod`, about 1 MB</sub> | Shows each line on screen while she says it, with her portrait beside it. Optional, and needs the crew voice. |

- **All 55 stock crew events** voiced: shots, penetrations, ricochets, non-pens, module and crew damage, fires, kills, ammo rack, base capture and the rest. A selectable voice has to cover every event or the missing ones go silent, so none are skipped.
- **Several takes per event**, shuffled so you don't hear the same line twice in a row.
- **Map intros for 52 maps** during the countdown, including the 2024 reworks and Grand Battle maps, plus a generic line for any map added after this release.
- **The 200 most played tanks**, each with countdown intros and kill lines of their own. See [The tanks she knows](#the-tanks-she-knows).
- **Situational lines** for first blood, rams, fire kills, long-range and higher-tier kills, damage milestones every 1,000 up to 10k, damage blocked, spotting assist, top or bottom tier, arty in the match, steamrolls, Kolobanov setups, odd deaths, friendly fire, base captures, two minutes left, comebacks, Ace and First Class, medals, win and loss streaks, and a garage greeting.
- **She cheers you on.** One kill short of Top Gun, Radley-Walters or Pool's Medal, she lets you know, and she gets properly excited when you're having a great game.
- **She waits her turn.** Her lines go through the game's own voice queue, so she doesn't talk over herself in a busy fight, and a line that's no longer relevant is dropped.
- **Callouts first, flavour second.** Most lines tell you what happened. About a third lean on WoT memes, and the bounces, non-pens and deaths are coy and personal.
- **She outranks special commanders.** Pick her once and she stays your voice in every tank.
- **The in-game voice volume slider works**, because she uses the game's crew voice channel.

<img src="art/promo/spotted.jpg" alt="Spotted, with style: the light bulb becomes Hollow Bell, a bell chime rings the instant you're lit, and she tells you about it a moment later" width="100%">

---

## The tanks she knows

During the countdown, if you're in one of the 200 most played tanks, she has something to say about it (three takes each). In battle, when **you** destroy one of them, she has a line for that tank by name (three takes each). Plus her old favourite, the Chrysler K.

<details>
<summary><b>All 200, by tier</b></summary>

**Tier XI:** Ares 90 C · AS-XX 40 t · Black Rock · BV-111 · BZ-79 · CAV 71 · Executor · Fauteur · Gorilla · Hacker · Hirschkäfer · Imbattable · KR-1 · Leopard 120 · PTZ-78 · Pz. Neu · STK-2 · Strv 107-12 · T803 · Taschenratte · Vz. 63P · WZ-219

**Tier X:** 60TP · AMX 13 105 · AMX 50 B · AMX M4 54 · Ares 90 · B-C 155 58 · B-C 25 t · Badger · BZ-75 · BZT-70 · Bélier · Canopener · Centurion AX · Coccodrillo · Concept 5 · Conqueror GC · CS-63 · DBV-152 · Dravec · Durendal · E 100 · E 50 M · EBR 105 · Foch 155 · Foch B · FV215b 183 · FV4005 · G.W. E 100 · Grille 15 · Ho-Ri 3 · IS-4 · IS-7 · Jg.Pz. E 100 · KPz 67 · Leopard 1 · M48 Patton · Manticore · Maus · Minotauro · Obj. 140 · Obj. 261 · Obj. 268 · Obj. 277 · Obj. 430U · Obj. 705A · Progetto 65 · Rhm. Pzw. · S. Conqueror · Sheridan · STB-1 · Strv 103B · T-100 LT · T110E3 · T110E4 · T110E5 · T57 Heavy · T92 HMC · Tesák · TVP T 50/51 · Type 5 H · Type 71 · UDES 15/16 · Victorious · Vz. 55 · WZ-113G FT · WZ-132-1

**Tier IX:** 212A · AE Phase I · Ares 85 · B-C 155 55 · B-C 25 t AP · Char Futur 4 · Char Mle. 75 · Cobra · Collector · Conway · Donnola · Dragon's Soul · E 50 · E 75 · Fantôme · GSOR 1006/7 · HWK 40 · Jagdtiger · Jezevec · Jg.Pz. E 90 · Kolczatka · Kpz EK I · Kunze Panzer · Leopard PT A · Leox · M53/M55 · Obj. 257 · Obj. 430 · Obj. 704 · Predatore · Saryuda · SPHT · Strv 103-0 · T30 · T49 · T95 · Tiger-Maus · Type 4 H · Type 68 · VPz 57 · WT auf Pz. IV · Ziqiang · Šelma

**Tier VIII:** 122 TM · Ares 75 · B-C 12 t · Blesk · Bourrasque · BZ-176 · Charioteer · CS-52 LIS · E 65 Zwilling · ELC EVEN 90 · GSOR 1008 · IS-3 · ISU-152 · Lorr. 155 51 · LT-432 · Löwe · M40/M43 · Progetto 46 · Prototipo 6 · Pz. 55 · Rhm.-B. WT · Saladin · SFAC 105 · Shadow · ShPTK-TVP · Skorpion · Skorpion G · Stridsyxa · Strv S1 · SU-130PM · T-44 · T28 Prototype · T32 · Tiger II · Type 57 · UDES 03 · VK 100.01 P · Windhund · XM57 · Škoda T 56

**Tier VII:** E 25 · G.W. Panther · IS · Jg.Pz. 7 Pfanne · M12 · Super Hellcat · T20 · T25/2 · T29 · Tiger (P) · Tiger I

**Tier VI:** E8 Sherman · FV304 · Hellcat · Jackson · KV-2 · M44 · M6 · T-34-85M · T-50-2 · T78 · Tiger 131 · VK 36.01 H · Škoda T 25

**Tier V:** KV-1 · M10 RBFM · Wolverine

**Tier IV:** M5 Stuart · Pz. III J

</details>

Her line about the tank you just destroyed beats her first blood, arty and higher-tier kill lines. A few rarer moments still come first: the medal chase at five, seven and nine kills, your third kill, and kills by ramming, by fire or from 400 m away. Each tank's kill line plays once per battle.

---

## Subtitles

<img src="art/promo/subtitles.jpg" alt="Subtitles with a face for every mood: her portrait and the line she is saying, in four example panels" width="100%">

The Subtitles file puts every line she speaks in battle on screen for as long as she is saying it, beside a portrait whose expression fits the line: smug for a kill, alarmed for a fire, annoyed for a bounce.

- It covers all 2,262 lines, the stock callouts and her own.
- The panel sits near the bottom of the screen. It hides with the HUD and while the team list is open.
- Subtitles show in battle. Her garage lines (greeting, medals, streaks) are voice only.
- It is optional: untick it in the installer, or leave the file out, and nothing else changes.

---

## Settings

<img src="art/promo/settings.jpg" alt="Her settings in the Mod Menu: one Hollow Bell page with tabs for voice lines, sixth sense and subtitles (a drawing of the page)" width="100%">

If you have **[Aslain's Mod Menu](https://github.com/Aslain/modmenu/releases/latest)** or IzeBerg's **ModsSettings API**, Hollow Bell adds one page to it, with a tab for each part you installed. Every control has a tooltip.

| Tab | What you can change |
|---|---|
| **Voice lines** | Six switches for her own lines: countdown lines, kill lines, damage, blocked and assist milestones, battle situation, battle results, and garage lines. Her standard crew callouts still follow Settings > Sound. |
| **Sixth sense** | Her spoken "spotted" line. The bell chime and the icon stay. |
| **Subtitles** | Show or hide them, show or hide her portrait, how high the panel sits, and how big it is. In Aslain's Mod Menu the real panel appears on screen while you move a control, so you see the result as you drag. Subtitle changes apply from the next battle. |

The switch at the top of the page turns all of it off at once. No Mod Menu? Nothing is missing: everything is simply on.

---

## Install

### One-click installer (recommended)

<img src="art/promo/installer.jpg" alt="One-click installer: finds your game, shows you the exact folder before it writes anything" width="100%">

1. Download **[HollowBell-Setup.exe](https://github.com/VagueDustin/wot-hollow-bell/releases/latest/download/HollowBell-Setup.exe)**.
2. Run it. It finds World of Tanks on its own: Steam libraries, Wargaming Game Center, the installed-programs list, a client that's running right now, and the usual `C:\Games` folders. If you have more than one copy, the one you played most recently is ticked.
3. Check the list, press **Install**, and confirm the folder it shows you (`...\mods\<game version>`). Nothing is written until you say yes.
4. Start the game and pick **Hollow Bell** under Settings > Sound > voice messages.

Not found? Press **Add folder...** and pick the folder that has `WorldOfTanks.exe` (for Steam, `World of Tanks` or the region folder inside it both work). The same window has **Uninstall**, and you can untick the spotted callout and icon, or the subtitles, if you only want the voice.

> [!NOTE]
> The installer isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info > Run anyway**. It only copies up to three `.wotmod` files into your game's `mods` folder.

The installer checks for a newer version when it opens, and the mod does too when you reach the garage, so you'll see a notice when an update is out. After a game patch, run the installer again: it reads the new version from the game and installs into the right folder.

### Using Aslain's Mod Manager?

Aslain's Mod Manager does a clean install by default: every time you update or change your mods, it empties the `mods` folder first, which removes any mod it didn't install itself, Hollow Bell included.

The installer handles this for you. When it sees the manager's `Aslain_custom_mods` folder in your game folder, it also copies Hollow Bell into `Aslain_custom_mods\mods\version\`, and the manager puts everything in that folder back at the end of each install. **Uninstall** clears it again.

Installing by hand? Copy the same `.wotmod` files into `Aslain_custom_mods\mods\version\` as well (the folder is really named `version`).

### From WGmods

Hollow Bell is approved on **[WGmods](https://wgmods.net/8307/)**, Wargaming's official mod site, so you can also get it there. New versions appear there after its review, so the newest one is always here first.

<details>
<summary><b>Manual install</b></summary>

1. Download the `.wotmod` files you want from the [latest release](https://github.com/VagueDustin/wot-hollow-bell/releases/latest).
2. Find your game folder:
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\World of Tanks\na` (or `eu`, `asia`)
   - **Wargaming Game Center:** usually `C:\Games\World_of_Tanks_NA` (or `_EU`, `_ASIA`)
3. Copy the files into `mods\<game version>\`, for example `mods\2.4.2.2\`. Use the folder that matches your game's version, even if there's a higher-numbered one. To check the version, open `version.xml`, next to the `mods` folder, and look for the line like `v.2.4.2.2`. If that folder isn't there, create it.
4. Delete any older `vaguedustin.hollowbell_*` files from that folder, so two versions don't load together.
5. Start the game.

```
World of Tanks\na\
  mods\
    2.4.2.2\
      vaguedustin.hollowbell_voice_1.4.4.wotmod
      vaguedustin.hollowbell_sixthsense_1.4.4.wotmod    (optional)
      vaguedustin.hollowbell_subtitles_1.4.4.wotmod     (optional)
```

> [!IMPORTANT]
> Every game patch changes the version folder. After a patch, move the files into the new `mods\<version>\` folder, or grab a newer release if the patch changed sound banks.

</details>

### Uninstall

Run the installer and press **Uninstall**, or delete the `vaguedustin.hollowbell_*.wotmod` files from `mods\<version>\` (and from `Aslain_custom_mods\mods\version\` if you use Aslain's Mod Manager). If Hollow Bell was your selected voice, the game falls back to the standard crew.

---

## Using it in game

1. Open **Settings > Sound**.
2. Under **voice messages**, pick **Hollow Bell**.
3. Play a battle. You'll hear her map intro during the countdown.

With Hollow Bell selected she also stays your voice in tanks with special commanders (event crews, crew skins with their own voice), which would normally swap in their own voice. Pick any other voice and special commanders work as usual.

The spotted mod needs no setting: the chime plays on every sixth sense trigger whatever voice you use, and the icon is always replaced. Map and situational lines only play while Hollow Bell is your crew voice. To switch groups of lines off or adjust the subtitles, see [Settings](#settings).

### Got Sergeant Biscuit too?

[Sergeant Biscuit](https://github.com/VagueDustin/wot-sergeant-biscuit) is my other crew voice. **Install as many voices as you like and pick one in Settings > Sound.** Each one only speaks while it's the voice you picked, so they never talk over each other.

**Only one sixth-sense add-on can be installed at a time**, because both replace the same spotted sound and icon. If Sergeant Biscuit's is already installed, the installer asks whether to swap it for Hollow Bell's or keep it. Whichever one you keep, its spoken "spotted" line stays quiet while the other girl is your crew voice; the sound and icon still play.

### When her lines play

Most situational lines play once per battle. In battle they join the game's voice queue with the stock callouts and wait for whatever is already playing. Urgent ones (two minutes, base capture, Kolobanov) jump ahead, and a line that waits too long is dropped.

<details>
<summary><b>Every situation and what triggers it</b></summary>

| Event | Trigger | Limit |
|---|---|---|
| `bell_map_<map>` | about 2 s into the pre-battle countdown | once per battle |
| `bell_tier_top`, `bell_tier_bottom` | countdown, when you're top or bottom tier (not in single-tier battles) | once |
| `bell_arty_in_match` | countdown, only when the battle has artillery | once |
| `bell_tank_<tank>` | countdown, in one of [the tanks she knows](#the-tanks-she-knows) | once |
| `bell_killed_<tank>` | you destroy one of the tanks she knows (beats first blood, arty and higher-tier kills; the medal chase, third kill, ram, fire and long-range kills come first) | once per tank |
| `bell_first_blood` | your kill is the first of the battle | once |
| `bell_kill_ram`, `bell_kill_fire` | you kill by ramming or by fire | once each |
| `bell_arty_killed` | you kill an SPG | once |
| `bell_kill_higher_tier` | you kill a higher-tier tank | once |
| `bell_kill_long_range` | you kill a tank 400 m or more away | once |
| `bell_kills_3` | your third kill | once |
| `bell_kills_5`, `bell_kills_7`, `bell_kills_9` | one kill short of Top Gun, Radley-Walters and Pool's Medal | once each |
| `bell_damage_1k` to `bell_damage_10k`, `bell_damage_own_hp` | your damage passes each 1,000 up to 10,000, or your own tank's health (a big jump calls only the highest) | once each |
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
| `bell_ace`, `bell_first_class` | you earn Ace Tanker or First Class, said when you're back in the garage | once |
| `bell_medal_kolobanov`, `bell_medal_pool`, `bell_medal_radley`, `bell_medal_high_caliber`, `bell_medal_top_gun` | you earn that medal, said when you're back in the garage | once each |
| `bell_streak_win3`, `bell_streak_loss3` | three wins or three losses in a row this session, said when you're back in the garage (leaving a battle early resets the count) | once per streak |
| `bell_greeting` | first time the garage is on screen | once per session |

End-of-battle lines, Ace and medals need you to stay in the battle until it ends; the Ace and medal lines then play in the garage, before any streak remark. Ammo rack kills can't be told apart from normal kills. Damage, blocked and assist totals come from the game's own battle stats, so they match your results screen.

</details>

---

## Compatibility

- **Tested on** World of Tanks 2.4.2.2 (NA, Steam client) with **Aslain's modpack and XVM** installed.
- **Aslain's Mod Manager:** its clean install removes mods it didn't install. The installer works around it, see [Using Aslain's Mod Manager?](#using-aslains-mod-manager).
- **Mod Menu:** optional. The settings page shows in Aslain's Mod Menu and in menus built on IzeBerg's ModsSettings API; the live subtitle preview needs Aslain's. You do not need Aslain's modpack for it: [download the menu](https://github.com/Aslain/modmenu/releases/latest) and the [OpenWG Gameface](https://gitlab.com/openwg/wot.gameface/-/releases) loader it runs on, and put both `.wotmod` files in your `mods/<game version>` folder. If you use his modpack, you may already have both.
- **Other voice mods:** fine. Each selectable voice adds its own entry to the voice list.
- **Sergeant Biscuit:** fine side by side; keep one of the two sixth-sense add-ons. See [Got Sergeant Biscuit too?](#got-sergeant-biscuit-too).
- **Other sixth sense sound mods:** the spotted mod remaps the `lightbulb`, `lightbulb_02` and `artillery_lightbulb` events. If another mod remaps the same events, only one wins, so keep one.
- **Other sixth sense icon mods:** anything else that ships `gui/flash/sixthSense.swf` conflicts with the icon. Keep one.
- **XVM:** XVM's `battle.xc` `sixthSense` block (offset, alpha, scale) still applies to the new icon. Set `"scale"` below 1 if you find her too big.
- **Lesta / Mir Tankov:** not tested.

## FAQ

**Hollow Bell isn't in the voice list.**
The voice `.wotmod` isn't in the folder the running game reads. Check that it's in the `mods\<version>\` folder that matches the version in `version.xml`, in the install you actually launch. Steam and Wargaming Game Center installs are separate folders.

**I hear the stock bulb sound, not Bell.**
The spotted `.wotmod` is missing, or another mod remaps the same sound events. Check for other sixth sense mods.

**Hollow Bell disappeared after I updated my mods.**
Aslain's Mod Manager empties the `mods` folder on every install. Run the Hollow Bell installer again: it also places her where the manager restores her from. See [Using Aslain's Mod Manager?](#using-aslains-mod-manager).

**How do I move, resize or turn off the subtitles?**
On the Hollow Bell page in the Mod Menu, under the Subtitles tab. Without a Mod Menu, run the installer again with subtitles unticked, or delete the subtitles `.wotmod`.

**I killed a tank she knows and she said something else.**
The medal chase at five, seven and nine kills, your third kill, and ram, fire and long-range kills come first. Each tank's kill line also plays once per battle, so a second kill on the same tank type gets a stock callout.

**She didn't say anything about my Ace Tanker.**
Ace, First Class and medal lines play in the garage after the battle, and only if you stayed in the battle until it ended. They can also be switched off under Battle results in [Settings](#settings).

**No map intro.**
Intros only play while Hollow Bell is your crew voice, and only if you load in before the countdown ends. Event and fun modes have no map intro.

---

## Credits and license

- **Hollow Bell** is a character from *Factions of Fate*, my board game. Character, voice lines, voice design and the spotted sticker are © VagueDustin. **All rights reserved**: no redistribution or reuse without permission.
- Sound banks built with [Audiokinetic Wwise](https://www.audiokinetic.com).
- *World of Tanks* is a trademark of Wargaming. This is an unofficial fan mod, not made, endorsed or supported by Wargaming. It changes sound and interface files only and gives no gameplay advantage beyond what the stock sixth sense already shows.

<div align="center"><sub>Provided by VagueDustin Enterprises™.</sub></div>
