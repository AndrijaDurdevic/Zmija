# Zmijica – Snake in C# (WinForms)

A pixelated Snake game with three stages, several kinds of food, special "teleport" moves and a versus mode
against a computer-controlled snake. Made by a team of three as the project for the *Računarski praktikum 3* (RP3)
course at the Faculty of Science, University of Zagreb (winter semester 2023/24).

This is a fork of the team repository [mihapetr/Zmija](https://github.com/mihapetr/Zmija).

<!-- TODO: add a screenshot or GIF of gameplay here -->

## Features

- **Main menu** with *Play Game*, *Versus AI*, *Options*, *Help* and *Exit*
- **Options** screen where every control (directions and the two teleport modifiers) can be rebound
- **Help** screen with the current controls and rules; pressing **P** pauses the game and shows it
- **Game over** screen with the final score
- **Three stages** with different wall layouts that repeat (1, 2, 3, 1, 2, 3, …). Reaching the goal length
  advances to the next stage and awards bonus points; after every third stage the level increases, the goal
  length grows by 2 and poison removes one more segment
- **Gaps in the outer walls**: leaving the board through a gap wraps the snake around to the opposite side
- **Score** starts at 1000 and drops by one per move, so the score running out also ends the game
- **Food types**
  - standard (yellow): the snake grows by one
  - poison (red, appears periodically): the snake loses several segments
  - power-up (cyan, appears periodically): for a few moves the snake either can pass through itself (70 %) or
    moves two cells per tick (30 %)
- **Pass-through cells** (grey): cells where the snake may cross its own body without dying
- **Special moves**
  - hold a number key on the numpad (1–9) and press a direction: jump *n* cells in that direction
  - hold the *teleport to edge* modifier and press a direction: move to the wall or edge in that direction
  - hold the *teleport to self* modifier and press a direction: move as far as possible in that direction,
    stopping just before the snake's own body (nothing happens if the body is not in that direction)
- **Versus AI mode**: on an open 30×30 board with a grid of pass-through cells, the player and a
  computer-controlled snake take turns moving and compete for the same food. The AI snake moves greedily
  towards the food while avoiding both snakes' bodies. Each food eaten by the player is worth more the longer
  the snake is; special moves are disabled in this mode.

## Controls (defaults)

| Key | Action |
|---|---|
| W / A / S / D | Move up / left / down / right |
| Numpad 1–9 + direction | Jump *n* cells |
| Shift + direction | Teleport to the edge |
| Space + direction | Move up to the snake's own body |
| P | Pause and show help |

All movement keys and both modifiers can be changed in **Options**.

## Building

Requires Windows and Visual Studio 2022 with the *.NET desktop development* workload
(.NET Framework 4.8).

1. Open `source_code/Zmijica/Zmijica.sln`.
2. Build and run (F5).

The user interface is in English; code comments, XML documentation comments and some identifiers are
in Croatian. The presentation (in Croatian) is in `docs/Zmijica.pptx`.

## Team

- Mihael Petrinjak ([mihapetr](https://github.com/mihapetr))
- Andrija Đurđević ([AndrijaDurdevic](https://github.com/AndrijaDurdevic))
- Jakov Milinković

## My contributions

I am Andrija Đurđević. According to `git blame -w -M -C` on the C# source files (excluding Windows Forms
designer files and the generated `AssemblyInfo.cs`), I wrote about half of the code (1,234 of 2,509 lines).
My parts were:

- the `Snake` class (snake body, movement, wrap-around and growing/shrinking when eating) and the `Food` types
- the food system: spawning standard food, poison and power-ups on free cells, and the power-up effects
  (passing through itself and double-speed movement)
- the pass-through cells and the collision checks for walls and the snake's own body
- the movement logic of the special moves (jump *n* cells, teleport to edge, teleport to own body), built on
  the key-handling code by Mihael
- the computer-controlled snake (`SnakeAI`) and its integration into the versus mode
- XML documentation comments in `Game`, `GameVersus`, `Snake` and `SnakeAI`

The window and drawing framework, the stage system, levels and scoring, menus, options and controls rebinding,
game-over screen and the versus mode itself were written by Mihael Petrinjak; the main menu design, options
screen layout and help screens by Jakov Milinković.
