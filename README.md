# Space Shooter Clone

[![CI](https://github.com/secretcloak/FOCP-project/actions/workflows/ci.yml/badge.svg)](https://github.com/secretcloak/FOCP-project/actions/workflows/ci.yml)

A 2D space shooter in C++ with SFML: ten levels, three lives, sound and a score to beat.

![Gameplay](docs/gameplay.png)

## Group Members
- Luqman Shahzad (507599).

## Credits
 Hamza Yaqoob (BE-EE 3rd semester) for function delete bullets and enemies.

## Project Description
"Space Shooter Clone" is a 2D space shooting game where the player controls a spaceship to defeat enemy ships while avoiding collisions. The game is designed with progressive difficulty, including increasing enemy strength, and a scoring system to track player performance. The player has three lives and loses one for each collision. The game ends when no lives are left or when the final level (Level 10) is completed. The project is implemented using the SFML (Simple and Fast Multimedia Library) framework.

## Features
- **Player Ship**: Move left or right and fire bullets to destroy enemies.
- **Enemies**: Randomly spawn with different movement patterns and speeds that increase with levels.
- **Bullets**: Player fires bullets to eliminate enemies.
- **Scoring System**:
  - +10 points for hitting an enemy.
  - -10 points for letting an enemy pass the screen.
- **Level Progression**:
  - Difficulty increases with each level (up to Level 10).
  - Enemies move faster as the level increases.
- **Win and Game Over Conditions**:
  - Win: Complete Level 10.
  - Game Over: Lose all three lives by colliding with enemy ships.
- **Sound Effects**:
  - Explosions when an enemy is destroyed.
  - Game over and victory soundtracks.
- **Reset Functionality**:
  - Restart the game after a game over or a win.
- **Replay and Exit Controls**:
  - Press `P` to play again.
  - Press `ESC` to exit the game.

## Architecture/Structure

- Main Components:
1. **Player**:
   - Controlled by keyboard inputs (`Left` and `Right` arrows to move, `Space` to shoot).
   - Player's position and movement are restricted within the screen bounds.

2. **Enemies**:
   - Stored in an array and dynamically spawn during gameplay.
   - Each enemy has randomized horizontal and vertical movement speeds.
   - Enemies bounce off screen edges and move down toward the player.

3. **Bullets**:
   - Stored in an array.
   - Fired by the player and move vertically upward.
   - Destroyed upon collision with an enemy or exiting the screen.

4. **Collision Detection**:
   - Bullets and enemies are checked for collisions.
   - Player and enemies are checked for collisions.

5. **Game Logic**:
   - **Level Progression**: Score thresholds determine level-ups.
   - **Score Management**: Incremented or decremented based on player actions.
   - **Reset Functionality**: Resets all variables (score, level, bullets, enemies) to their initial state once the player presses `P` after a game over or a win.

6. **Graphics**:
   - Player, enemies, and background are rendered using SFML textures.
   - Text is used to display the score and level.

7. **Audio**:
   - Sound effects for explosions, game over, and victory.

## How to Run the Project

You need a C++17 compiler, CMake and **SFML 2.6** (SFML 3 changed its API and does not work).

On Ubuntu or Debian:

```bash
sudo apt install cmake g++ libsfml-dev
git clone https://github.com/secretcloak/FOCP-project.git
cd FOCP-project
cmake -S . -B build
cmake --build build
./build/space_shooter
```

Run the game from the repository folder, because it loads its files from `Assets/`.

On Windows, open `Project1.sln` in Visual Studio and change the SFML include and
library folders in the project properties to where you unpacked SFML 2.6.

### How to Play:
1. Use `Left Arrow` and `Right Arrow` keys to move your spaceship.
2. Press `Spacebar` to shoot bullets at enemies.
3. Avoid collisions with enemy ships.
4. Destroy enemies to score points and progress through levels.
5. After a win or a game over, press `P` to play again.
6. Exit the game with `ESC`.

### Folder Structure:
```
FOCP-project/
├── Assets/          # Textures, sounds and font
├── Main.cpp         # Source code
├── CMakeLists.txt   # Build on Linux, macOS or Windows
├── Project1.sln     # Visual Studio project
└── README.md
```
