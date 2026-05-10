# 🚀 Space Invaders — C++ with Raylib

> A classic arcade game rebuilt from scratch using **C++** and **Object-Oriented Programming**, powered by the **Raylib** graphics library.  
> Developed as a semester project at **IBA Karachi**.

---

## 🎮 About the Game

Space Invaders is one of the most iconic arcade games ever made. In this version, you control a spaceship at the bottom of the screen and must destroy waves of alien invaders before they reach you — all while dodging their bullets and keeping your lives intact.

This project was built entirely in C++ with a strong focus on applying core OOP principles in a real, working game environment.

---

## 🕹️ How to Play

| Action | Key |
|---|---|
| Move Left | ← Left Arrow Key |
| Move Right | → Right Arrow Key |
| Shoot | Spacebar |
| Restart | R (after Game Over or Win) |

- You start with **3 lives**
- Every enemy you destroy gives you **10 points**
- Destroy **all enemies** to win
- Getting hit by an enemy bullet costs **1 life**
- Lose all lives and it is **Game Over**

---

## ✨ Features

- Smooth player movement and shooting mechanics
- Multiple rows of alien invaders moving in synchronized waves
- Enemies fire bullets downward toward the player
- Live score display updated in real time
- Lives counter shown at the top of the screen
- **YOU WIN** screen when all invaders are eliminated
- **GAME OVER** screen when all lives are lost
- Press **R** to instantly restart and play again

---

## 🏗️ OOP Concepts Used

This project demonstrates all four pillars of Object-Oriented Programming:

### 1. Classes and Objects
Every element in the game is represented as a class with its own data and behavior:

| Class | Responsibility |
|---|---|
| `Game` | Controls the main game loop, rendering, and game state |
| `Player` | Manages spaceship position, movement, and shooting |
| `Enemy` | Handles alien behavior, wave movement, and formation |
| `Bullet` | Controls projectile movement for both player and enemies |
| `SpaceInvaders` | Entry point that initializes and runs the entire game |

### 2. Encapsulation
All class data members are kept **private**. They are only accessed or modified through **public methods**, protecting the internal state of each object from outside interference.

```cpp
class Player {
private:
    float x, y;       // Position — private, not directly accessible
    int lives;        // Lives — only modified through methods
    int score;

public:
    void MoveLeft();
    void MoveRight();
    void Shoot();
    int GetLives();
    int GetScore();
};
```

### 3. Inheritance
`Player` and `Enemy` both inherit from a common base class `Entity`, which holds shared properties like position, speed, and the draw method. This avoids code repetition.

```cpp
class Entity {
public:
    float x, y;
    virtual void Draw() = 0;   // Pure virtual function
    virtual void Update() = 0;
};

class Player : public Entity { ... };
class Enemy  : public Entity { ... };
```

### 4. Polymorphism
Virtual functions allow `Player` and `Enemy` to have their **own versions** of `Draw()` and `Update()`, even though they are called through the same base class pointer. This makes the game loop clean and flexible.

### 5. Abstraction
The `Game` class hides all complex logic — collision detection, score updates, enemy wave resets — behind a simple interface. The `main.cpp` file only needs to call:

```cpp
Game game;
game.Run();
```

---

## 🛠️ Built With

- **Language:** C++ (C++17)
- **Graphics Library:** Raylib 5.0
- **Compiler:** g++ / MinGW
- **IDE:** Visual Studio Code

---

## 📁 Project Structure

```
Space-Invaders/
│
├── s.cpp                -- Entry point, main game loop, global variables
├── Entity.h             -- Abstract base class for all game entities
├── Spaceship.h          -- Player spaceship class
├── Alien.h              -- Alien enemy class
├── Laser.h              -- Player bullet class
├── AllienBullets.h      -- Enemy bullet class
├── Game.h               -- Game logic, collision detection, rendering
└── assets/
    ├── Rocket.png       -- Spaceship sprite
    └── alien_2.png      -- Alien sprite
```

---

## ⚙️ How to Build and Run

**Step 1 — Clone the repository**
```bash
git clone https://github.com/SagarKataria234/Space-Invaders
```

**Step 2 — Install Raylib**

Download from: https://www.raylib.com

Or on Linux:
```bash
sudo apt install libraylib-dev
```

**Step 3 — Compile**
```bash
g++ main.cpp Game.cpp Player.cpp Enemy.cpp Bullet.cpp -o SpaceInvaders -lraylib -lopengl32 -lgdi32 -lwinmm
```

**Step 4 — Run**
```bash
./SpaceInvaders
```

---

## 👨‍💻 Authors

This project was developed by students of **IBA Karachi** as part of their coursework.

| Name | ERP |
|---|---|
| Sagar Kataria | 32422 |
| Anosha Kumari | 33429 |
| Kartar Singh | 32431 |

---

## 📚 Course

**Object Oriented Programming**  
Institute of Business Administration (IBA), Karachi
