# Ping Pong Game (Player vs. CPU)

A classic Pong game written in C++ with a graphical interface. I built it to practice core programming skills and Object-Oriented Programming (OOP), and it features a simple computer-controlled opponent.

## Features

- Single-player mode against a CPU opponent
- Graphical window with a green court, center line, and live score for both sides
- Ball collision detection against both paddles
- OOP design with separate classes for the player, the CPU, and the ball

## Tech Stack

- **Language:** C++
- **Graphics:** raylib

## CPU Opponent

The left-side paddle is controlled by the computer. Each frame, the CPU receives the ball's y-coordinate and moves its paddle up or down to follow it. This keeps the logic simple and easy to follow.

## Object-Oriented Design

| Concept | How it is used |
| :--- | :--- |
| Classes and objects | `Player`, `Cpu`, and `Ball` are separate classes, each with its own position, size, and speed |
| Encapsulation | Each class handles its own `Update` and `Draw` methods, so the main loop stays short |
| Abstraction | The main loop calls `cpu.Update(ball.y)` without needing to know how the CPU decides its move |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ZiZ0U1/Ping_Pong_Game.git
cd Ping_Pong_Game
```

### 2. Build

```bash
g++ main.cpp -o pingpong -lraylib
```

Raylib needs to be installed first. If your setup is different, link raylib in your compiler settings instead.

### 3. Run

```bash
./pingpong
```

## Controls

You play the right-side paddle.

| Action | Key |
| :--- | :--- |
| Move up | Up arrow |
| Move down | Down arrow |
| Exit | Close the window |

## Author

ZiZ0U1
