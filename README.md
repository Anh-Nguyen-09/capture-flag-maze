# Cướp Cờ Mê Cung (Capture the Flag Maze)

A playable prototype of a 5-minute capture-the-flag game set in the Astraeum world. You lead a squad through a dungeon maze, scout for the enemy flag, and defend your own against a bot opponent.

## How it plays

- **5-minute matches** against a bot team.
- **Two squads per side:** an offense squad led by a controllable leader who scouts and leads 6 followers, and a defense squad where a defense leader guards the flag with 5 teammates.
- **Maze-dungeon map** with walls, random rooms, chests, and items, plus fog of war.
- **Simple commands:** Attack and Defend orders, WASD-style 4-direction movement, and buttons to interact, retreat, and attack. Combat is a basic attack followed by a skill on cooldown.
- **Leader succession:** when a leader falls, the second-in-command takes over instantly, with no pause screen.
- **Before the match:** set your roster order and formation.
- **Camera and alerts:** the camera zooms on the controlled leader with a minimap, and a flashing alarm plus automatic "return to defend" triggers when the flag room is under attack.

## Run it

Open `index.html` in any browser. It is a single self-contained file with no build step. Fonts (Press Start 2P, VT323, Be Vietnam Pro) load from Google Fonts.

## Status

- Playable single-player prototype against a bot.
- Online multiplayer is not built yet.
- Balance was checked with 30 simulated bot-vs-bot matches (kills and survivors per side), and mobile touch controls have not been tested on a real device.

## Credits

- Game design, direction, and playtesting: Anh Nguyen.
- Built with an AI coding agent (Claude Code), which wrote the code under my direction.
- Character sprites come from the Astraeum Tower project: [seis-606-zodiac-academy-hub](https://github.com/Anh-Nguyen-09/seis-606-zodiac-academy-hub).
