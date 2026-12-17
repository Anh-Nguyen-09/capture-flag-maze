# Capture the Flag Maze

A playable prototype of a 5-minute capture-the-flag game set in the Astraeum world. You lead a squad through a dungeon maze, scout for the enemy flag, and defend your own against a bot opponent.

## How it plays

- **5-minute matches** against a bot team.
- **Two squads per side:** an offense squad of 7 (a controllable leader who scouts, plus 6 followers) and a defense squad of 5 that guards the flag.
- **Maze-dungeon map** with walls, random rooms, chests, and items, plus fog of war.
- **Simple controls:** Attack and Defend orders, WASD or arrow keys to move, and E to interact, F to attack, R to retreat, Q to switch leader (on-screen buttons on mobile). Combat is a basic attack followed by a skill on cooldown.
- **Leader succession:** when a leader falls, the next character in line takes over instantly, with no pause screen.
- **Before the match:** set your roster order and formation.
- **Camera and alerts:** the camera zooms on the controlled leader with a minimap, and a flashing alarm plus automatic "return to defend" triggers when the flag room is under attack.

## Run it

Play it in your browser: https://anh-nguyen-09.github.io/capture-flag-maze/

No install or build step is needed. Fonts (Press Start 2P, VT323, Be Vietnam Pro) load from Google Fonts.

## Status

- Playable single-player prototype against a bot.
- All in-game text is in English.
- Online multiplayer is not built yet.
- Balance was checked with 30 simulated bot-vs-bot matches (kills and survivors per side), and mobile touch controls have not been tested on a real device.

## Credits

- Game design, direction, and playtesting: Anh Nguyen.
- Built with an AI coding agent (Claude Code), which wrote the code under my direction.
- Character sprites come from the Astraeum Tower project: [seis-606-zodiac-academy-hub](https://github.com/Anh-Nguyen-09/seis-606-zodiac-academy-hub).
