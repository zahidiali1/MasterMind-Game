# MasterMind Game

A MasterMind game implemented in **C** with **SDL2**, featuring both a **terminal** version and a **graphical (UI)** version.  
Built at Hassan II University (Casablanca) — awarded **Best MasterMind Game**.

## Features
- Classic MasterMind gameplay (code-breaking with feedback)
- Two playable modes:
  - **Terminal version**
  - **SDL2 graphical version**
- Game logic implemented in C

## Tech Stack
- C
- SDL2

## Project Structure
```text
MasterMind-Game/
├── README.md
└── MasterMind/
    ├── MasterMind.xcodeproj/          # Xcode project
    ├── mastermind_scores.txt
    └── MasterMind/                    # Main project folder
        ├── Makefile                   # SDL build (macOS/Homebrew paths)
        ├── build_macos.sh             # macOS build helper script
        ├── src/                       # Core game logic (console + shared modules)
        │   ├── main.c
        │   ├── joueur.c / joueur.h
        │   ├── robot.c  / robot.h
        │   ├── joker.c  / joker.h
        │   └── score.c  / score.h
        ├── sdl/                       # SDL2 graphical version
        │   └── mastermind_sdl.c
        ├── assets/
        │   └── fonts/
        ├── data/
        ├── main                       # Prebuilt binary (may be macOS-only)
        └── mastermind_sdl             # Prebuilt binary (may be macOS-only)
