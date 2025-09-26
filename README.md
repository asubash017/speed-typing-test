# Speed Typing Test (Terminal-Based)

A terminal-based **Speed Typing Test** built in Python using the `curses` library.  
This program measures your typing speed (WPM) and highlights correct/incorrect characters in real-time.

---

## Features

- Randomly loads lines from `text.txt` for typing practice.
- Real-time WPM (Words Per Minute) calculation.
- Highlights correct characters in **green** and incorrect ones in **yellow**.
- Supports **Backspace** and **ESC** to exit.
- Works entirely in the terminal using Python's `curses` module.

---

## Getting Started

### Requirements

- Python 3.x
- `curses` library (built-in on Linux/Mac; for Windows, use `windows-curses`)

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/speed-typing-test.git
cd speed-typing-test
Install dependencies (if on Windows):pip install windows-curses
Prepare your text.txt file:
