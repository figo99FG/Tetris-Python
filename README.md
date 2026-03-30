# Tetris — Python

A fully playable Tetris clone built in Python using **Tkinter** for the GUI and **pygame** for music playback. Features multithreaded game management, dynamic difficulty scaling, persistent score saving, and an instant-drop mechanic.

---

## 🎮 Features

- All 7 standard tetrominos (O, L, J, Z, T, S, I) with full rotation and wall-kick logic
- Dynamic difficulty — speed increases every 5 lines cleared
- Instant drop (spacebar) for fast-paced play
- Pause / resume with music sync
- Mute / unmute background music
- Persistent score saving to `scores.csv` on exit
- Player name entry screen on launch
- Game over detection with immediate reset on keypress
- Thread-safe game state using `threading.Lock` and `threading.Event`

---

## 🛠️ Tech Stack

- **Language**: Python 3
- **GUI**: `tkinter`
- **Audio**: `pygame.mixer`
- **Concurrency**: `threading` (Lock, Thread, Event)
- **Data persistence**: `csv`

---

## 📁 Project Structure

```
Tetris/
├── Final_Tetris.py   # Main game — Tetris logic, GUI, threading, music
├── Tetris.mp3        # Background music
├── scores.csv        # Auto-generated on first save (player name + score)
└── README.md
```

---

## ⚙️ Requirements

```bash
pip install pygame
```

Python's `tkinter` is included in the standard library. If missing on Linux:
```bash
sudo apt install python3-tk
```

---

## 🚀 How to Run

```bash
python3 Final_Tetris.py
```

A name entry window appears first. Enter your name (or leave blank for "Guest"), then the game starts automatically.

---

## 🎹 Controls

| Key | Action |
|---|---|
| `←` / `→` | Move left / right |
| `↓` | Soft drop |
| `↑` | Rotate piece |
| `Space` | Instant drop |
| `P` | Pause / resume |
| `M` | Mute / unmute music |
| `R` | Restart game |
| `Q` | Quit and save score |

---

## 🏗️ Architecture

The game is split across three classes managed by a `ThreadManager`:

```
ThreadManager
├── Thread 1 → get_player_name()    (Tkinter name entry window)
├── Thread 2 → start_game()         (main game loop, waits for name)
├── Thread 3 → toggle_pause()       (pause control)
└── Thread 4 → MusicPlayer          (pygame audio)

Application (tk.Frame)
└── Tetris                          (pure game logic — no GUI dependencies)
```

`Tetris` handles all game state (field, score, level, tetromino position). `Application` renders the canvas and delegates input to `Tetris`. Thread safety is enforced with `move_lock` on all state mutations.

---

## 📊 Scoring

| Lines cleared | Points (× level+1) |
|---|---|
| 1 | 40 |
| 2 | 100 |
| 3 | 300 |
| 4 (Tetris) | 1200 |

Level increases every 5 lines. Speed scales as `0.66^level` seconds per tick.

---

## 👤 Author

**Figo Figo** — BSc Networking & Security, Middlesex University London  
🌐 [figo.me.uk](https://figo.me.uk) · 💼 [LinkedIn](https://www.linkedin.com/in/figo-figo-1204642b2)
