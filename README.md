# 2048 Game in C++

This is a terminal-based implementation of the classic **2048 game**, written in C++.

## About the Game

2048 is a single-player sliding puzzle game where the goal is to combine tiles of the same number until you reach the **2048 tile**.  
Each move spawns a new tile (2 or 4), and the game ends when no moves are left.

This project is built in a single C++ file (`2048.cpp`) and runs directly in the console.

## Features

- Terminal-based interface with colored tiles
- Keyboard controls (`W`, `A`, `S`, `D`)
- Win condition at tile 2048
- Leaderboard system stored in `leaderboard.txt`
- Simple and easy-to-read C++ logic

## Controls

| Key | Action   |
|-----|----------|
| **W** | Move Up    |
| **A** | Move Left  |
| **S** | Move Down  |
| **D** | Move Right |
| **M** | Exit Game  |

## Menu Options

When starting the program, you will see:
1. **New Game** → Start a new game  
2. **Leaderboard** → Show best scores from `leaderboard.txt`  
3. **Exit** → Quit the program  

## Screenshot

![2048 Game Screenshot](2048pic.png)


## How to Run

1. Make sure you have a C++ compiler installed (e.g., `g++`).
2. Open terminal and navigate to the project folder.
3. Compile the code:
```bash
g++ 2048.cpp -o 2048
