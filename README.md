# 🎮 Tic Tac Toe AI – Minimax Algorithm

An interactive Tic Tac Toe game where a human player competes against an AI-powered computer opponent using the **Minimax Algorithm**.

This project was developed as part of the **Artificial Intelligence (AI) course** at the Egyptian E-Learning University (EELU).

## 📌 Project Overview

The game is played on a 3×3 board:
- **Human Player:** O
- **Computer (AI):** X

The AI uses the Minimax search algorithm to explore possible future game states and select the best possible move based on the outcomes of both players.

The game supports different starting options, allowing either the human or the computer to play first.

## 🧠 AI Algorithm

### Minimax Algorithm

Minimax is a recursive search algorithm used for decision-making in two-player games.

- **MAX (Computer):** Tries to maximize the score.
- **MIN (Human):** Tries to minimize the score.
- The algorithm explores possible moves until it reaches a winning, losing, or draw state.

### Evaluation Function

The game evaluates terminal states using the following scores:

| Outcome | Score |
|---|---:|
| Computer wins | +10 |
| Human wins | -10 |
| Draw | 0 |

**Depth-Based Score Adjustment:**

- `score - depth`: Encourages the AI to win in fewer moves.
- `score + depth`: Encourages the AI to delay a loss as long as possible.

## ⚙️ Features

- AI opponent powered by Minimax.
- Interactive 3×3 game board.
- Human and computer turn management.
- Option to let the computer play first.
- Automatic win and draw detection.
- Highlighting the winning combination.
- Score tracking for both players and draws.
- New Game and Reset Score options.

## 🛠️ Technologies Used

- **Python**
- **Google Colab**
- **ipywidgets**
- **IPython.display**

## 📂 Main Functions

| Function | Description |
|---|---|
| `isMovesLeft()` | Checks whether empty cells remain. |
| `winning_line()` | Detects winning combinations across rows, columns, and diagonals. |
| `evaluate()` | Evaluates the current board state. |
| `minimax()` | Recursively explores possible game states and returns the best score. |
| `findBestMove()` | Determines the best move for the AI. |

## ▶️ How to Run

1. Open the project notebook in Google Colab.
2. Run the code cells in order.
3. Wait for the game interface to appear.
4. Select an empty cell to play as O.
5. The computer automatically responds as X.
6. Use **New Game** to start another round.
7. Use **Reset Score** to clear the scoreboard.


## 📸 Screenshots

### Initial Game Board
![Initial Board](Initial-Board.JPG)

### Computer Wins
![Computer Wins](Computer-Wins.JPG)

### Computer Stars
![Computer Stars](Computer-Stars.JPG)

### Draw
![Draw](Draw.JPG)


## 🚀 Future Improvements

- Implement **Alpha-Beta Pruning** to reduce the number of game states evaluated and improve Minimax search efficiency.
- Explore additional AI strategies and optimization techniques.
- Enhance the game interface and user experience.

## 👥 Team Members

Developed collaboratively by:

- Maria Akmal Awad
- Mary Ashraf Mourice
- Menna Allah Gamal Abdel Miniem
- Yomna Mohamed Ebrahim
- Yomna Abdelaziz Awad

## 🎓 Acknowledgment

We would like to express our sincere appreciation to our teaching assistants for their guidance, support, and valuable feedback throughout this project.

---

**Course:** Artificial Intelligence (AI)  
**University:** Egyptian E-Learning University (EELU)

