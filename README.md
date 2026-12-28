<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a></p>

<p align="center"><img src="assets/banner-snow.png" alt="BA Scout: scouting, replay overlays and a 3D replay map for Broken Arrow" width="100%"></p>

<p align="center">
  <a href="https://github.com/TNT331/ba-scout-releases/releases/latest"><img src="https://img.shields.io/github/v/release/TNT331/ba-scout-releases?label=latest&color=4f9cf0" alt="Latest version"></a>
  <a href="https://github.com/TNT331/ba-scout-releases/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fba-scout-global.bascout.workers.dev%2Fv1%2Fbadge%2Fdownloads&logo=github" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-portable-1e2229" alt="Windows, portable">
  <img src="https://img.shields.io/badge/English%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-1e2229" alt="English and Japanese">
</p>

<p align="center"><b><a href="https://github.com/TNT331/ba-scout-releases/releases/latest">⬇ Download the latest version</a></b></p>

# <img src="assets/logo.png" width="34" align="top" alt=""> BA Scout

Scouting, replay overlays and a 3D replay map for Broken Arrow.

> ❄ **Snow season:** until the end of February the app has its snow look: falling snow in the menu, frost on the panels and icicles along the top. Turn it off with the "Snow theme" switch bottom left.

<p align="center"><img src="assets/snow.svg" alt="" width="100%"></p>

## ❄ What's new in 3.33.8

Bug fixes:
- **Faster lookups when BATRACE is slow:** a stuck request no longer holds things up for a minute. After 8 s BA Scout asks on the other channel too.
- **Channel light:** amber "BATRACE slow" when BATRACE takes too long, instead of red "No connection".
- **Esc and Back:** Esc on a replay goes back, and Back returns you to where you were scrolled.
- **Replays:** click a player's name to open their profile.
- **Maps:** water, forest and roads show properly on every map again (fixed in 3.33.7).
- **Snow theme** replaces the Christmas look.

All changes are in the [release notes](https://github.com/TNT331/ba-scout-releases/releases).

<p align="center"><img src="assets/snow.svg" alt="" width="100%"></p>

## Features

### Live match scouting and overlay
BA Scout picks up your match by itself and shows every player in the lobby, allies and enemies: ELO, skill, K/D, win rate, last 10 games, decks, cheater warnings and what each player wins or loses in ELO. The same scouting shows on top of the game, with a hotkey to show or hide it.

<img src="assets/live.jpg" alt="Live match page" width="100%">

### Player profiles
Search any player by name or ID: skill for their ELO, ELO trend, win rate, K/D, game by game results, their maps, the deck they're likely to bring and the units they use, with warnings like air or helicopter openers.

<img src="assets/app-player.jpg" alt="Player profile" width="100%">

### Replay map
Every downloaded replay gets a map of the battle (idea from BA-Briefing by JohnJinHM): the real terrain, buildings, tree lines and capture zones of the competitive maps, with every unit moving on it.

<img src="assets/app-map-3d.jpg" alt="3D replay map: units, capture zones, missiles and smoke over the real terrain" width="100%">

- **3D models for each unit type** (about 85, blue and red) with turrets that aim, smoke and fire when damaged, hit flashes, wrecks, aircraft at height and helicopters that fly like helicopters.
- **What happened, where:** shots, missiles, artillery, smoke screens, supply ranges, occupied buildings, spawn points and a kill feed with unit icons and points.
- **Player controls:** play / pause, back and forward 10 s, speed 1× to 16×, one time slider for the map, stats and graphs. W A S D to move, middle mouse button to turn.

<table>
<tr>
<td width="50%" valign="top"><b>2D, one simple symbol per unit type</b><br><br><img src="assets/app-map-2d.jpg" alt="2D replay map with unit symbols" width="100%"></td>
<td width="50%" valign="top"><b>Full screen with the stats next to it</b><br><br><img src="assets/app-map-full.jpg" alt="Replay map full screen with the stats panel" width="100%"></td>
</tr>
</table>

**Replay page:** score, phases and zones, army value and other graphs for teams or every player, and each player's units, losses and kills at any moment. The map sits in a small window, half screen or full screen.

<img src="assets/app-replay-page.jpg" alt="Replay page with graphs and the small map" width="100%">

<table>
<tr>
<td width="50%" valign="top"><b>Unit models</b><br><br><img src="assets/models.jpg" alt="Some of the 3D unit models" width="100%"></td>
<td width="50%" valign="top"><b>Maps built from the game's own files</b><br><br><img src="assets/new-maps.jpg" alt="Coal Mountain, Daugavpils, Kadaga Military Base, Nuclear Lenin and Tallinn Fortress" width="100%"></td>
</tr>
</table>

### Replay overlays in the game
While you watch a replay in the game, BA Scout puts a StarCraft 2-style observer UI on top. It follows the replay's clock by reading the screen, so pauses, speed and skips are picked up by themselves.

<img src="assets/replay-bar.jpg" alt="Replay top bar" width="100%">

<table>
<tr>
<td width="55%" valign="top"><b>Kill feed</b> with the game's own unit icons<br><br><img src="assets/replay-killfeed.jpg" alt="Replay kill feed" width="100%"></td>
<td width="45%" valign="top"><b>Player panels on number keys:</b> overview, units on the map, units lost, kills<br><br><img src="assets/replay-overview.jpg" alt="Replay overview panel" width="100%"></td>
</tr>
</table>

### Game review
Open any recent game: the winner, MVP and SVP, decks, each player's score for that game and ELO before and after.

<img src="assets/game.jpg" alt="Game review page" width="100%">

### Cheater tracking
- **Global cheater list** shared by every BA Scout user. Suspected and listed players are flagged in your lobby. Report a cheater from inside the app; admins can list them directly.
- **Your own marks:** mark a player as a cheater or suspicious with a note. BA Scout warns you when they show up again, even under a new name.

<img src="assets/app-admin-mark.jpg" alt="Player page: your own marks, the global list and the Mark as cheater button" width="100%">

### My decks
Every deck of each Steam account on this PC, with its units. Transfer copies a deck to another account (the original is never changed); Remove takes a deck off the signed-in account after a confirmation (BA Scout keeps a copy).

<img src="assets/app-decks.jpg" alt="My decks page" width="100%">

### Settings
Overlay position, size, columns and auto-hide, player colours (or the game's own), hotkeys, startup with Broken Arrow, and English or Japanese.

<img src="assets/app-settings.jpg" alt="Settings page" width="100%">

### Smaller things
- Favourites: pin players to check on them quickly
- Main and smurf accounts: BA Scout notices another Steam account and lets you switch between them
- Last 10 games as coloured squares, wins and losses at a glance
- Each player's deck with the game's specialization badges and flags
- Team breakdown of the enemy (and your own) decks and factions
- "Played with before" and a "You" tag on games you played in too
- Current ELO next to the ELO from any past game
- Automatic updates: new versions show up bottom left and install with one click
- Diagnostics file to send when something goes wrong
- Portable: no installer, nothing written outside its folder
- A winter look in December and early January (can be turned off)

The live match and game review screenshots use made-up players.

BA Scout only reads the game's log file and public match data. It never touches the game's memory or network traffic.

## Install
1. Open **Releases** (right side) and download `BA-Scout-Portable-<version>.zip` from the newest release.
2. Unzip it anywhere you can write to (not inside Program Files).
3. Start `BA Scout.cmd` (or `BA Scout\BA Scout.exe`).

## Updates
From 3.30.0 on, BA Scout shows new versions bottom left (yellow = minor, red = major) and updates itself when you click.

## Planned features

### Deeper match history
- Unit usage per phase: the match split into three 15-minute phases (shorter matches show the phases they reached)
- In-depth player and team analysis: damage per unit, how long units survive, usage by unit category, and each player compared with their team and the lobby

### Observer (watching a live match)
- Scouting both teams while you spectate, without counting the match as one of yours
- Pointing to the replay once the match is over

<p align="center"><img src="assets/snow.svg" alt="" width="100%"></p>

Open source (GPL-3.0): code at https://github.com/TNT331/ba-scout.
