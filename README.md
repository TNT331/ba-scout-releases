<p align="center"><img src="assets/banner.png" alt="BA Scout: live scouting overlay for Broken Arrow" width="100%"></p>

<p align="center">
  <a href="https://github.com/TNT331/ba-scout-releases/releases/latest"><img src="https://img.shields.io/github/v/release/TNT331/ba-scout-releases?label=latest&color=4f9cf0" alt="Latest version"></a>
  <a href="https://github.com/TNT331/ba-scout-releases/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fba-scout-global.bascout.workers.dev%2Fv1%2Fbadge%2Fdownloads&logo=github" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-portable-1e2229" alt="Windows, portable">
  <img src="https://img.shields.io/badge/English%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-1e2229" alt="English and Japanese">
</p>

<p align="center"><b><a href="https://github.com/TNT331/ba-scout-releases/releases/latest">⬇ Download the latest version</a></b></p>

# <img src="assets/logo.png" width="34" align="top" alt=""> BA Scout

Live player scouting overlay for Broken Arrow.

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
- Replay ID with a copy button on every game, to find anyone's game in the in-game Match History

### Replay and observer UI rework
- Replay overlay in the style of StarCraft 2's observer UI, shown while you watch a replay in the game
- Follows the replay's clock: pause, speed up and skip are picked up automatically
- Units panel: one row per player with the units they have alive, and a hotkey to cycle to units lost and damage dealt
- Real unit icons, added over time
- Team bars: units alive, value on the map, units lost and damage dealt
- A solid top bar with score, zones held, clock and phase, replacing the game's own top bar during replays
- Fits every resolution, UI scale and windowed mode

Open source (GPL-3.0): code at https://github.com/TNT331/ba-scout.
