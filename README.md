# 🧬 Game of Life in C

A C implementation of John Conway's famous cellular automaton **Game of Life**. The program initializes a randomized $10 \times 10$ grid board and simulates grid state transitions across a user-defined number of generations.

---

## ✨ Features

* **Custom Generation Count:** User-configurable number of generation steps per run.
* **Random Initial State:** Automatic seed-based matrix generation ($10 \times 10$) with randomized live and dead cells.
* **Neighborhood Evaluation:** Accurate 8-neighbor Moore neighborhood checking with boundary protection.
* **Double Buffering:** Uses two matrix buffers to compute state transitions synchronously without race conditions.
* **Replay Capability:** Interactive CLI prompt allowing multiple simulation runs without restarting the application.

---

## 📜 Rules of the Game

1. **Underpopulation:** Any live cell with fewer than two live neighbors dies.
2. **Survival:** Any live cell with two or three live neighbors lives on to the next generation.
3. **Overpopulation:** Any live cell with more than three live neighbors dies.
4. **Reproduction:** Any dead cell with exactly three live neighbors becomes a live cell.

---

## 🚀 How to Run

### Prerequisites
* A C compiler (e.g., `gcc`, `clang`, or MinGW on Windows).

### Compilation
Open your terminal inside the project directory and compile the source file:

```bash
gcc GameOfLife.c -o GameOfLife

Execution
Run the compiled executable:

Windows:
DOS
GameOfLife.exe
Linux / macOS:
Bash
./GameOfLife
🛠️ Built With
C Language

Standard C Libraries (stdio.h, stdlib.h, time.h, locale.h)

📄 License
This project is open-source and available under the MIT License.
