<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a></p>

<p align="center"><img src="assets/banner.png" alt="BA Scout: scouting and replay overlays for Broken Arrow" width="100%"></p>

<p align="center">
  <a href="https://github.com/TNT331/ba-scout-releases/releases/latest"><img src="https://img.shields.io/github/v/release/TNT331/ba-scout-releases?label=latest&color=4f9cf0" alt="Latest version"></a>
  <a href="https://github.com/TNT331/ba-scout-releases/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fba-scout-global.bascout.workers.dev%2Fv1%2Fbadge%2Fdownloads&logo=github" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-portable-1e2229" alt="Windows, portable">
  <img src="https://img.shields.io/badge/English%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-1e2229" alt="English and Japanese">
</p>

<p align="center"><b><a href="https://github.com/TNT331/ba-scout-releases/releases/latest">⬇ Download the latest version</a></b></p>

# <img src="assets/logo.png" width="34" align="top" alt=""> BA Scout

Scouting and replay overlays for Broken Arrow.

## New in 3.33: replay overlays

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

Also new in 3.33:
- Per-player breakdown on the game page: units per type, categories and logistics share
- "Game breakdown" button on the live page after a match
- Replay ID with a copy button on every game, to find it in the in-game Match History
- Plain blue and red player colours by default (the game's own colours if you choose them)
- Overlays go on the screen the game is on, and only show while the game is in front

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
- **Automatic updates** – new versions show up bottom left and install with one click.

### Smaller things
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

## Screenshots

**Game review:** the winner, MVP and SVP, decks and each player's score

<img src="assets/game.jpg" alt="Game review page" width="100%">

**Player profile:** stats, recent games, maps and the units they use

<img src="assets/player.jpg" alt="Player profile" width="100%">

**ELO history and most used units**

<img src="assets/elo.jpg" alt="ELO over the last 20 games and most used units" width="100%">

BA Scout only reads the game's log file and public match data. It never touches the game's memory or network traffic.

## Install
1. Open **Releases** (right side) and download `BA-Scout-Portable-<version>.zip` from the newest release.
2. Unzip it anywhere you can write to (not inside Program Files).
3. Start `BA Scout.cmd` (or `BA Scout\BA Scout.exe`).

## Updates
From 3.30.0 on, BA Scout shows new versions bottom left (yellow = minor, red = major) and updates itself when you click.

## Planned features

### Deeper match history
- Timeline slider: drag to any minute of a match and see each player's units deployed, alive and lost at that moment
- Unit usage per phase: the match split into three 15-minute phases (shorter matches show the phases they reached)
- In-depth player and team analysis: damage per unit, how long units survive, usage by unit category, and each player compared with their team and the lobby

### Observer (watching a live match)
- Scouting both teams while you spectate, without counting the match as one of yours
- Pointing to the replay once the match is over

Open source (GPL-3.0): code at https://github.com/TNT331/ba-scout.
