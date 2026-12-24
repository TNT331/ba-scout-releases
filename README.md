<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a></p>

<p align="center"><img src="assets/banner-holiday.png" alt="BA Scout: scouting, replay overlays and a 3D replay map for Broken Arrow. Happy holidays!" width="100%"></p>

<p align="center">
  <a href="https://github.com/TNT331/ba-scout-releases/releases/latest"><img src="https://img.shields.io/github/v/release/TNT331/ba-scout-releases?label=latest&color=4f9cf0" alt="Latest version"></a>
  <a href="https://github.com/TNT331/ba-scout-releases/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fba-scout-global.bascout.workers.dev%2Fv1%2Fbadge%2Fdownloads&logo=github" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-portable-1e2229" alt="Windows, portable">
  <img src="https://img.shields.io/badge/English%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-1e2229" alt="English and Japanese">
</p>

<p align="center"><b><a href="https://github.com/TNT331/ba-scout-releases/releases/latest">⬇ Download the latest version</a></b></p>

# <img src="assets/logo.png" width="34" align="top" alt=""> BA Scout

Scouting, replay overlays and a 3D replay map for Broken Arrow.

> ❄ **Happy holidays!** Until January 10 the app wears its winter look: snow in the menu, twinkling lights, a Santa hat on the logo and icicles along the top. Turn it off with the "Holiday theme" switch bottom left.

<p align="center"><img src="assets/lights.svg" alt="" width="100%"></p>

## 🎄 New in 3.33.4 and 3.33.5: the replay map

Every replay now has a map of the battle (idea from BA-Briefing by JohnJinHM): the real terrain, buildings, tree lines and capture zones of the competitive maps, with every unit moving on it.

<img src="assets/map-3d.jpg" alt="3D replay map: units, capture zones, missiles and smoke over the real terrain" width="100%">

- **3D models for each unit type** (about 85, blue and red) with turrets that aim, smoke and fire when damaged, hit flashes, wrecks, aircraft flying at height and helicopters that fly like helicopters.
- **What happened, where it happened:** shots, missiles, artillery fire missions, smoke screens, supply piles with their range, occupied buildings, spawn points and a kill feed with unit icons and points. Impacts land at the moment and place of the kill.
- **Player controls:** play / pause, back and forward 10 s, speed 1× to 16×, and one time slider for the map, stats and graphs. Move with W A S D, turn with the middle mouse button.

<table>
<tr>
<td width="50%" valign="top"><b>Close up in 3D</b><br><br><img src="assets/map-3d-close.jpg" alt="Close 3D view of the replay map" width="100%"></td>
<td width="50%" valign="top"><b>2D with a simple symbol per unit type</b> (each unit's own game icon when you zoom right in)<br><br><img src="assets/map-2d.jpg" alt="2D replay map with unit symbols" width="100%"></td>
</tr>
</table>

**Three sizes:** a small 2D map next to the scoreboard (the play controls sit on the scoreboard), half screen next to the stats, or full screen with a stats panel you can hide.

<table>
<tr>
<td width="50%" valign="top"><b>Small window</b><br><br><img src="assets/map-small.jpg" alt="Replay page with the small 2D map" width="100%"></td>
<td width="50%" valign="top"><b>Half screen</b><br><br><img src="assets/map-half.jpg" alt="Replay map next to the stats and graphs" width="100%"></td>
</tr>
</table>

**Unit models**

<img src="assets/models.jpg" alt="Some of the 3D unit models: tanks, IFVs, cars, rocket artillery, helicopters and jets" width="100%">

**Replay graphs:** army value, units on the map, points spent, value destroyed, value lost, kills, match points and capture zones, for teams or every player. Click or drag on a graph to jump there. Replays open at the start, after deployment.

**3.33.5:** maps face the same way as in the game, and the newer maps were rebuilt from the game's own files: the real Coal Mountain, Daugavpils, and sharper Kadaga Military Base, Nuclear Lenin and Tallinn Fortress (these five don't have single buildings yet).

<img src="assets/new-maps.jpg" alt="Coal Mountain, Daugavpils, Kadaga Military Base, Nuclear Lenin and Tallinn Fortress" width="100%">

### 🎁 Also new

**My decks** (new page in the sidebar): every deck of each Steam account on this PC, with their units. Transfer copies a deck to another account (the original is never changed); Remove takes a deck off the signed-in account after a confirmation (BA Scout keeps a copy).

<img src="assets/decks.jpg" alt="My decks page" width="100%">

- **ELO estimate in live matches:** how much each player gains for a win or loses for a loss, on the Live page and the overlay.
- Match history shows a big VICTORY or DEFEAT when you played.

<p align="center"><img src="assets/lights.svg" alt="" width="100%"></p>

## Replay overlays (new in 3.33)

While you watch a downloaded replay in the game, BA Scout now puts its own observer UI on top, in the style of StarCraft 2. It follows the replay's clock by reading the screen: pauses, speed (x0.25 to x4) and skips are picked up by themselves.

**Top bar:** score, replay time, phase and time left, zones and destroyed bars, and two contested bars: units on the map (left) and their value (right), Alpha against Bravo. Shows who surrendered when a game ended early.

<img src="assets/replay-bar.jpg" alt="Replay top bar" width="100%">

<table>
<tr>
<td width="55%" valign="top"><b>Kill feed:</b> who killed what, with the game's own unit icons (loadouts included), newest on top, up to 15 at once.<br><br><img src="assets/replay-killfeed.jpg" alt="Replay kill feed" width="100%"></td>
<td width="45%" valign="top"><b>Overview (key 2):</b> units, value and kills / losses for every player, with bars to compare.<br><br><img src="assets/replay-overview.jpg" alt="Replay overview panel" width="100%"></td>
</tr>
</table>

**Left panels, switched with number keys:** 2 Overview, 3 Units on the map, 4 Units lost, 5 Kills, each as game icons with counts, most first. 1 hides them.

<img src="assets/replay-units.jpg" alt="Units on the map panel" width="100%">

<table>
<tr>
<td width="50%" valign="top"><b>Units lost (key 4)</b><br><br><img src="assets/replay-lost.jpg" alt="Units lost panel" width="100%"></td>
<td width="50%" valign="top"><b>Kills (key 5)</b><br><br><img src="assets/replay-kills.jpg" alt="Kills panel" width="100%"></td>
</tr>
</table>

Also in 3.33:
- Per-player breakdown on the game page: units per type, categories and logistics share
- "Game breakdown" button on the live page after a match
- Replay ID with a copy button on every game, to find it in the in-game Match History
- Plain blue and red player colours by default (the game's own colours if you choose them)
- Overlays go on the screen the game is on, and only show while the game is in front

<p align="center"><img src="assets/lights.svg" alt="" width="100%"></p>

## What it does

### Main features
- **Live match scouting** – picks up your match by itself and shows every player in the lobby, allies and enemies, with ELO, skill, K/D, win rate and recent form.
- **In-game overlay** – the same scouting on top of the game, with a hotkey to show or hide it.
- **Player profile lookup** – search any player and see their stats, recent games, decks and most used units.
- **Game review** – open any recent game: winner, each player's score for that game, MVP and SVP, decks, ELO before and after.
- **Cheater tracking** – a shared cheater list for every BA Scout user, with suspected players flagged during your matches. Report a cheater from inside the app.
- **Your own marks** – mark a player as a cheater or suspicious, add a note, and see it whenever you meet them again.
- **Favourites** – pin players to check on them quickly.
- **Main and smurf accounts** – BA Scout notices when you play on another Steam account and asks whether it's your main or a smurf. Switch between your accounts from the sidebar.
- **Replay overlays** – a StarCraft 2-style observer UI over replays: top bar with contested units and value bars, kill feed with real unit icons, and player panels on number keys.
- **Replay map** – the battle on the real map, in 3D or 2D, with player controls, a time slider and graphs for teams or every player.
- **My decks** – every deck of each of your Steam accounts; copy one to another account or remove it.
- **Automatic updates** – new versions show up bottom left and install with one click.

### Smaller things
- ELO estimate in live matches: what each player gains for a win or loses for a loss
- Last 10 games shown as coloured squares, wins and losses at a glance
- After a match, every player's score for the game that just ended
- Each player's deck shown with the game's specialization badges and flags
- Team breakdown of the enemy (and your own) decks and factions
- Most played maps and how each player does on them
- "Played with before" – players you've met in earlier matches
- "You" tag on games you played in too
- Current ELO next to the ELO from any past game
- Player colours you can change
- Hotkeys for the overlay and the main tabs
- Option to open BA Scout together with Broken Arrow
- English and Japanese
- Diagnostics file to send when something goes wrong
- Portable: no installer, nothing written outside its folder
- A winter look in December and early January (can be turned off)

## ❄ Screenshots

**Live match:** every player in the lobby with ELO, skill, K/D, win rate, last 10 games and cheater warnings

<img src="assets/live.jpg" alt="Live match page" width="100%">

**Game review:** the winner, MVP and SVP, decks and each player's score

<img src="assets/game.jpg" alt="Game review page" width="100%">

**Player profile:** stats, recent games, maps and the units they use

<img src="assets/player.jpg" alt="Player profile" width="100%">

**ELO history and most used units**

<img src="assets/elo.jpg" alt="ELO over the last 20 games and most used units" width="100%">

The screenshots use made-up players.

BA Scout only reads the game's log file and public match data. It never touches the game's memory or network traffic.

## Install
1. Open **Releases** (right side) and download `BA-Scout-Portable-<version>.zip` from the newest release.
2. Unzip it anywhere you can write to (not inside Program Files).
3. Start `BA Scout.cmd` (or `BA Scout\BA Scout.exe`).

## Updates
From 3.30.0 on, BA Scout shows new versions bottom left (yellow = minor, red = major) and updates itself when you click.

## Planned features

### Deeper match history
- ~~Timeline slider: drag to any minute of a match and see each player's units deployed, alive and lost at that moment~~ Done in 3.33.4 (replay page)
- Unit usage per phase: the match split into three 15-minute phases (shorter matches show the phases they reached)
- In-depth player and team analysis: damage per unit, how long units survive, usage by unit category, and each player compared with their team and the lobby

### Observer (watching a live match)
- Scouting both teams while you spectate, without counting the match as one of yours
- Pointing to the replay once the match is over

<p align="center"><img src="assets/lights.svg" alt="" width="100%"></p>

Open source (GPL-3.0): code at https://github.com/TNT331/ba-scout.
