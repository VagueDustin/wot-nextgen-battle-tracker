<div align="center">

<img src="art/cover.png" alt="NextGen Battle Tracker: an animated team health panel for World of Tanks. Three moments of the panel: a lead change, a kill streak and a victory, each with both teams' health bars, the score and the tanks of both teams as class icons." width="100%">

# NextGen Battle Tracker for World of Tanks

**An animated team health panel that shows the whole battle at a glance: both teams' health, the score, every tank by class with its own health bar, base captures, your personal mission, and a callout the moment the battle turns.**

<a href="https://github.com/VagueDustin/wot-nextgen-battle-tracker/releases/download/v1.0.1/NextGenBattleTracker-1.0.1-Setup.exe"><img src="art/badges/download.svg" alt="Download the Windows installer"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-battle-tracker/releases/download/v1.0.1/vaguedustin.nextgenbattletracker_1.0.1.wotmod"><img src="art/badges/download-wotmod.svg" alt="Download the .wotmod file for a manual install"></a>
<a href="https://github.com/VagueDustin/wot-nextgen-battle-tracker/releases"><img src="art/badges/releases.svg" alt="All release files"></a>
<a href="https://wgmods.net/8365/"><img src="art/badges/wgmods.svg" alt="NextGen Battle Tracker on WGmods, Wargaming's official mod site"></a>

Version 1.0.1 · World of Tanks 2.4.2.2 · settings in Aslain's Mod Menu · free

Found a problem? Tell me.

</div>

---

## The top of your screen, rebuilt

The game's own panel at the top of the screen gives you two bars and a score. It tells you who is ahead. It does not tell you what is left on each side, or that the battle just turned.

NextGen Battle Tracker takes that panel's place. It is built on the game's modern HTML interface, not Flash, and it replaces no game files. Everything on it moves for a reason: damage leaves a trail, a kill flips the score, a team in trouble starts to breathe, and the turning points get a banner you can read without looking away from your gun.

<img src="art/battle.gif" alt="A battle in progress: the two health bars drain, the score counts up, tank icons grey out as tanks are destroyed, and banners call out the moments." width="100%">

<table>
<tr>
<td width="50%"><img src="art/lead.jpg" alt="The lead changes hands: a LEAD CHANGE banner under the score, and an orange chip with the 1,176 health the enemy just lost." width="100%"></td>
<td width="50%"><img src="art/capture.jpg" alt="My team capturing a base: a green plate under the score with two tanks in the circle, 64% and 0:40 left." width="100%"></td>
</tr>
<tr>
<td width="50%"><img src="art/mission.jpg" alt="The personal mission card under the score: two conditions done with ticks, one still open." width="100%"></td>
<td width="50%"><img src="art/victory.jpg" alt="The last enemy tank is destroyed: a large VICTORY banner with confetti over the panel." width="100%"></td>
</tr>
</table>

## New in 1.0

- **1.0.1:** updated for World of Tanks 2.4.2.2.
- **Base captures in the panel.** The game's capture bar hangs right on the tank lineup. The panel hides it and shows each capture as a plate under the score: how far along it is, how many tanks are in the circle, and the time left.
- **Held up or done.** The plate says BLOCKED or STOPPED in grey when a capture is held up, and CAPTURED when the base falls. Two captures at once stack.
- **Nothing overlaps.** Callouts and the mission card move down under the plates while a capture is on.
- **A switch for it.** "Base capture in the panel" off gives you the game's own bar back.
- **Played in live battles.** The mission card from 0.4.0 has now worked in real battles, with each condition's count. So has the capture plate.

<details>
<summary>Earlier versions</summary>

#### New in 0.4.1

- **Colour-blind all the way down.** With the game's colour-blind setting on, the red end of each tank's small health bar and a failed mission condition turn purple too, like the enemy team.
- **Installs into the right folder.** The installer puts the mod in the mods folder your game actually loads, the one named for its version, also when a folder for the next version is already there.

#### New in 0.4.0

- **Your personal mission as a card under the score**, with every condition and its count.
- **MISSION COMPLETE**: a callout and the game's own mission sound when every main condition is done.
- **Team health bars switch.** Turn the long bars off and each team's lineup moves up beside the score.
- **The game's own team colours.** The panel now uses exactly the green and red of the game's own panel.

#### New in 0.3.0

- **The first public version**: both teams' health, the score, every tank by class, the callouts, and a settings page with your own team colours.

</details>

---

## What it shows

### Team health

<img src="art/panel.png" alt="The panel half way through a battle: both teams' segmented health bars with the numbers at the outer ends, the score in the middle, and every tank lined up below." width="100%">

One slanted bar per team in ten segments, with the team's health as a number at the outer end. Damage leaves a white trail before the bar catches up. A team under a quarter of its health breathes, and sustained heavy damage sets the end of the bar burning. When one hit takes a large piece out of a team, an orange chip shows the amount.

### The score

Tanks destroyed by each team, on team colour blocks in the middle. Under it, a thin strip shows each team's share of all the health left, and a tab gives the difference as a number, pointing at the team in front.

### Every tank, by class

<img src="art/panel-full-teams.png" alt="Fifteen tanks a side at the start of a battle, in class colours, with dividers between the classes." width="100%">

Under each team's bar, every tank in the battle as its class icon.

- **Coloured by class, not by team:** heavy red, medium yellow, light green, tank destroyer blue, artillery purple.
- **Ordered** heavy, medium, light, tank destroyer, artillery, with a small divider between classes.
- **A health bar under each live tank**, green when full, through yellow, down to red.
- **Destroyed tanks greyed out**, so you can count what is left of each class in a glance.
- **A white tick over your own tank** and a gold tick over your platoon mates.

### Callouts

<img src="art/kills.gif" alt="Several tanks destroyed in a row: the score counts up and a KILL STREAK banner appears." width="100%">

A banner under the score for the moments worth a glance.

| Callout | When |
| --- | --- |
| FIRST BLOOD | the first tank of the battle is destroyed |
| KILL STREAK x2, x3... | one team destroys several tanks in a row |
| LEAD CHANGE | the team with more health left changes |
| COMEBACK | a team that was well behind takes the lead |
| DECISIVE LEAD | one team pulls far ahead |
| CRITICAL | a team drops under a quarter of its health |
| LAST TANK | a team is down to one tank |
| YOU ARE OUT | your own tank is destroyed |
| PLATOON DOWN | a platoon mate is destroyed |
| VICTORY, DEFEAT | a team is wiped out |
| MISSION COMPLETE | every main condition of your personal mission is done |

The callouts are in English.

### Your personal mission

<img src="art/panel-mission.png" alt="The mission card under the score: the mission's name on a green header, then three conditions. Two have ticks and full counts, the third is still open." width="100%">

The game's own mission tracker hangs over the top of the screen, right where the tank lineup is. The panel hides it and draws your mission itself: a card under the score with the mission's name and every condition with its count and a progress bar. Finished conditions get a tick, and a condition glows for a moment when its count moves.

- **Out of your way by default:** the card shows while you hold Alt. It can also stay up all the time, or pop up for a few seconds whenever a count moves.
- **A sound when the mission is done**, the game's own mission sound, with the MISSION COMPLETE callout. Both can be switched off.
- **The mission's text is the game's own**, in your game's language. I checked every personal mission's condition names, and the longest English one fits.
- The card shows only when the game itself would show its tracker: a personal mission is selected and it counts for the tank you are in.

### Base capture

<img src="art/panel-capture.png" alt="A capture plate under the score in the enemy's red: two tanks in the circle at one end, 64% in the middle, 0:40 left at the other end, and a bar along its foot filling from the enemy's side." width="100%">

The game's capture bar also hangs over the top of the screen, right on the tank lineup. While the panel is up, it hides that bar and shows each capture as a plate under the score, in the capturing team's colour.

- **How far along it is**, in big numbers, with a bar that fills from the capturing team's side.
- **How many tanks are in the circle**, and the time left.
- **Held up or done:** BLOCKED or STOPPED in grey when the capture is held up, CAPTURED when the base falls.
- **Two at once:** when both bases are being taken, the two plates stack, the one further along on top.
- Callouts and the mission card move down under the plates while a capture is on. The "Base capture in the panel" switch gives you the game's own bar back.

---

## In motion

**The opening.** The panel builds itself at the start of the battle.

<img src="art/intro.gif" alt="The panel assembling itself at the start of a battle." width="100%">

**The lead changes hands.**

<img src="art/lead-change.gif" alt="The lead passes from one team to the other and a LEAD CHANGE banner appears." width="100%">

**The last tank, then the result.**

<img src="art/victory.gif" alt="One team is down to its last tank, then it is destroyed and the VICTORY banner appears." width="100%">

---

## Settings

A page in [Aslain's Mod Menu](https://github.com/Aslain/modmenu/releases/latest), under NextGen Battle Tracker. Everything but the main switch applies at once, also in the middle of a battle. Without a Mod Menu the mod still works, with the defaults below.

| Setting | Default | What it does |
| --- | --- | --- |
| Enabled | on | The whole mod. Off: the game's own panel. Switching it back on takes effect from the next battle. |
| Team health bars | on | Each team's long health bar. Off: the bars go and the tank lineup moves up into their place. |
| Tank lineup | on | The row of class icons under each team's bar. |
| Health bar under each tank | on | The small green to red bar under every live tank. |
| Marks for my tank and platoon | on | The white and gold ticks. |
| Team health numbers | on | The number at the outer end of each bar. |
| Health difference | on | The tab under the score. |
| Panel size | 100% | 70% to 150%, on top of the game's interface scale. |
| Callouts | on | The banner under the score, the result included. |
| Base capture in the panel | on | Captures as plates under the score. Off: the game's own capture bar, which sits on top of the lineup. |
| Big hit numbers | on | The orange chip with the amount. |
| Opening animation | on | The build at the start of a battle. |
| Mission tracker | in the panel, while Alt is held | Your personal mission as a card under the score: while Alt is held, always, or on progress. Or the game's own tracker (which sits on top of the panel), or none. |
| Sound when a mission is complete | on | The game's own mission sound when every main condition is done. |
| My own team colours | off | See below. |
| My team, Enemy team | the game's green and red | Any colour, from the menu's colour picker. |

### Colours and the colour-blind setting

With "My own team colours" off, the panel uses the game's team colours, the same green and red as its own panel, and it follows the game's own colour-blind setting: turn that on in the game and the enemy team turns purple here as well, and so does the red end of each tank's small health bar and a failed mission condition.

<img src="art/panel-colour-blind.png" alt="The panel with the game's colour-blind setting on: the enemy team is purple." width="100%">

Turn "My own team colours" on and pick any two colours you like. They win over the colour-blind setting.

<img src="art/panel-own-colours.png" alt="The panel with a blue team against an orange team." width="100%">

The class colours and the tanks' green to red health bars stay the same either way.

### Trim it down

Every part can be switched off on its own. Without the team health bars, the lineup moves up beside the score:

<img src="art/panel-no-bars.png" alt="The panel without the long team health bars: each team's lineup sits right beside the score, with the health numbers at the outer ends." width="100%">

And without the lineup:

<img src="art/panel-no-lineup.png" alt="The panel with only the two health bars and the score." width="100%">

And it fits bigger battles, thirty a side:

<img src="art/panel-30.png" alt="Thirty tanks a side." width="100%">

---

## Install

**The installer (one click).**

1. Close the game.
2. Download [`NextGenBattleTracker-1.0.1-Setup.exe`](https://github.com/VagueDustin/wot-nextgen-battle-tracker/releases/download/v1.0.1/NextGenBattleTracker-1.0.1-Setup.exe) and run it.
3. It finds your game, removes older copies of the mod, and, when Aslain's modpack is installed, also copies the mod into Aslain's `Aslain_custom_mods` folder so a clean install does not wipe it.

The installer is unsigned, so Windows SmartScreen asks once: click "More info", then "Run anyway".

**Or by hand.**

1. Close the game.
2. Download [`vaguedustin.nextgenbattletracker_1.0.1.wotmod`](https://github.com/VagueDustin/wot-nextgen-battle-tracker/releases/download/v1.0.1/vaguedustin.nextgenbattletracker_1.0.1.wotmod).
3. Find your game folder:
   - **Steam:** `C:\Program Files (x86)\Steam\steamapps\common\World of Tanks\na` (or `eu`, `asia`)
   - **Wargaming Game Center:** usually `C:\Games\World_of_Tanks_NA` (or `_EU`, `_ASIA`)
4. Copy the file into `mods\<game version>\`, for example `mods\2.4.2.2\`. Use the folder that matches your game's version, even if there's a higher-numbered one (some mods make the next patch's folder early). To check the version, open `version.xml`, next to the `mods` folder, and look for the line like `v.2.4.2.2`. If that folder isn't there, create it.
5. Delete any older `vaguedustin.nextgenbattletracker_*` file from that folder, so two versions don't load together.
6. Start the game.

```
World of Tanks\na\
  mods\
    2.4.2.2\
      vaguedustin.nextgenbattletracker_1.0.1.wotmod
```

> [!IMPORTANT]
> Every game patch changes the version folder. After a patch, move the file into the new `mods\<version>\` folder, or run the installer again.

### From WGmods

NextGen Battle Tracker is approved on **[WGmods](https://wgmods.net/8365/)**, Wargaming's official mod site, so you can also get it there. New versions appear there after its review, so the newest one is always here first.

### Using Aslain's Mod Manager?

Aslain's Mod Manager does a clean install by default: every time you update or change your mods, it empties the `mods` folder first, which removes any mod it didn't install itself, this one included. The installer already handles this by copying the mod into `Aslain_custom_mods`.

For a manual install, copy the same `.wotmod` file into `Aslain_custom_mods\mods\version\` in your game folder as well (the folder is really named `version`). The manager puts everything in that folder back at the end of each install.

### Updates

Once per game session, in the garage, the mod reads one small file from this page to see whether a newer version is out. If there is one, you get a single notice in the garage's notification centre. It never downloads or installs anything by itself, and it sends nothing about you.

### Uninstall

Run the installer again and press Uninstall, or delete the `vaguedustin.nextgenbattletracker_*.wotmod` file from `mods\<version>\` (and from `Aslain_custom_mods\mods\version\` if it is there). The game's own panel comes straight back. Nothing else was changed.

---

## When it steps aside

A missing panel is worse than the stock one, so the mod hands the game's own panel back rather than leave a gap.

- **It only takes over once it has drawn.** The game's panel is hidden after the new one has put its first frame on screen, never before.
- **Battle types without the standard team panel.** If the battle has no panel of the kind it replaces, the mod does nothing in that battle.
- **It follows the game.** It hides during battle loading and the kill cam, and with the rest of the interface when you switch that off.
- **If something it depends on has changed**, after a game update or because of another mod, it stands down for the battle and gives the game's panel back.

## Fair play

The panel shows what the game already tells you: each team's health, who is alive, and each tank's class. Each tank's health comes from the same game data that feeds the game's own team totals and the health bars in its player lists.

- No enemy positions, reload timers or aim points.
- No information from outside the battle: no player statistics, no win chance.
- No telemetry. The only network access is the update notice described above.

It replaces no game files, and it never writes to your saved game settings.

---

## Compatibility

- **Game version:** World of Tanks 2.4.2.2 (NA client tested). Other regions and Lesta are not tested.
- **Other mods that replace the panel at the top of the screen** (team health or score panels): remove them first. I have not tested it alongside one.
- **Mod Menu:** optional for the panel, needed for the settings page. Aslain's Mod Menu is the one I build for. You do not need Aslain's modpack for it: [download the menu](https://github.com/Aslain/modmenu/releases/latest) and the [OpenWG Gameface](https://gitlab.com/openwg/wot.gameface/-/releases) loader it runs on, and put both `.wotmod` files in your `mods/<game version>` folder. If you use his modpack, you may already have both.
- **Needs nothing else.** No other mod or library has to be installed.

## Tested

- **Played in live battles** on the NA client: the panel itself, the tank lineup, taking the place of the game's own panel, the slimmer layout without the team health bars, the team colours, the callouts, the mission card with each condition's count, and the base capture plate.
- **Covered by my offline tests, but not yet seen in a battle:** the MISSION COMPLETE callout and its sound, a capture shown as BLOCKED, STOPPED or CAPTURED, two captures at once, the settings page beyond its first switches (the size slider and the colour pickers included), the colour-blind colours, and the update notice.
- **Being looked into:** a tester with the game's colour-blind setting on still saw red enemies in 0.4.0. I have not found the cause yet. The mod writes the colours it draws to the game's log (`python.log` or `game.log` in the game folder), so if it happens to you, send me that file.
- **Not in it yet:** tank names or tiers, and translations of the callouts.

The battles behind the panel on this page are my own screenshots, softened. The fights on the panel are made up to show each part.

## FAQ

**I still see the game's own panel.**
Either the battle type has no panel the mod replaces (see [When it steps aside](#when-it-steps-aside)), or the file isn't in the folder the running game reads. Check that it's in the `mods\<version>\` folder that matches the version in `version.xml`, in the install you actually launch. Steam and Wargaming Game Center installs are separate folders.

**Where did my personal mission tracker go?**
The mod hides it, because it sits in the same place as the tank lineup, and draws your mission itself: hold Alt to see it. To have it up all the time, or the game's own tracker back, change "Mission tracker" on the settings page.

**I hold Alt and no mission shows.**
The card shows only when the game would show its own tracker: a personal mission is selected, and it counts for the tank you are in. Check that in the garage first.

**Can I have the old red and green back while using the colour-blind setting?**
Yes. Turn on "My own team colours" and pick them.

**It disappeared after I updated my mods.**
Aslain's Mod Manager empties the `mods` folder on every install. See [Using Aslain's Mod Manager?](#using-aslains-mod-manager).

**How do I turn it off without uninstalling?**
The Enabled switch at the top of the NextGen Battle Tracker page in the Mod Menu.

---

## Credits and license

- NextGen Battle Tracker is © VagueDustin. **All rights reserved**: no redistribution or reuse without permission.
- The numbers are set in Saira Condensed, under the SIL Open Font License. The licence text is packed in the mod beside the font.
- *World of Tanks* is a trademark of Wargaming. This is an unofficial fan mod, not made, endorsed or supported by Wargaming.
- Also from me: [NextGen Minimap](https://github.com/VagueDustin/wot-nextgen-minimap), my battle minimap, [NextGen Reticle](https://github.com/VagueDustin/wot-nextgen-reticle), my crosshair mod, and [Hollow Bell](https://github.com/VagueDustin/wot-hollow-bell) and [Sergeant Biscuit](https://github.com/VagueDustin/wot-sergeant-biscuit), two crew voices that react to your battle.

<div align="center"><sub>Provided by VagueDustin Enterprises™.</sub></div>
