# BA Scout downloads

[![Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fba-scout-global.bascout.workers.dev%2Fv1%2Fbadge%2Fdownloads&logo=github)](https://github.com/TNT331/ba-scout-releases/releases)
[![Latest version](https://img.shields.io/github/v/release/TNT331/ba-scout-releases?label=latest&color=4f9cf0)](https://github.com/TNT331/ba-scout-releases/releases/latest)

Live player scouting overlay for Broken Arrow.

## What it does

### Main features
- **Live match scouting** – picks up your match by itself and shows every player in the lobby, allies and enemies, with ELO, skill, K/D, win rate and recent form.
- **In-game overlay** – the same scouting on top of the game, with a hotkey to show or hide it.
- **Player profile lookup** – search any player and see their stats, recent games, decks and most used units.
- **Game review** – open any recent game: winner, each player's score for that game, MVP and SVP, decks, ELO before and after.
- **Cheater tracking** – a shared cheater list for every BA Scout user, with suspected players flagged during your matches. Report a cheater from inside the app.
- **Your own marks** – tag players you want to remember (good teammate, cheater, troll…) and see the tag whenever you meet them again.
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
- Player colours you can change, matching the game
- Hotkeys for the overlay and the main tabs
- Option to open BA Scout together with Broken Arrow
- English and Japanese
- Diagnostics file to send when something goes wrong
- Portable: no installer, nothing written outside its folder

BA Scout only reads the game's log file and public match data. It never touches the game's memory or network traffic.

## Install
1. Open **Releases** (right side) and download `BA-Scout-Portable-<version>.zip` from the newest release.
2. Unzip it anywhere you can write to (not inside Program Files).
3. Start `BA Scout.cmd` (or `BA Scout\BA Scout.exe`).

## Updates
From 3.30.0 on, BA Scout shows new versions bottom left (yellow = minor, red = major) and updates itself when you click.

Open source (GPL-3.0): code at https://github.com/TNT331/ba-scout.
