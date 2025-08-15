# 🧩 Sudoku Solver (Java)
This repository contains a *Sudoku Solver* implemented in Java using a *backtracking algorithm*.  
The program takes a partially filled 9×9 Sudoku board and fills it according to the standard Sudoku rules.

## 📜 Rules of Sudoku
The rules for solving a standard 9×9 Sudoku puzzle are:

1. Each row must contain the digits *1–9* exactly once.
2. Each column must contain the digits *1–9* exactly once.
3. Each of the nine 3×3 subgrids (also called boxes or regions) must contain the digits *1–9* exactly once.
4. Empty cells are represented by the character '.' in the board.

## ⚙️ How the Solver Works
The solver uses a *backtracking algorithm*:
- It searches for an empty cell ('.').
- Tries placing numbers from *1* to *9* in that cell.
- Checks if the number placement is valid using the isSafe() method.
- If valid, it moves to the next cell.
- If the board becomes invalid at any point, it *backtracks* and tries a different number.
- This continues until the entire board is filled correctly.
- 
## 📂 File Structure

SudokuSolver.java   # Main solver implementation with backtracking

## 🚀 How to Run
1. *Clone the repository:*
   ```bash
   git clone https://github.com/<your-username>/sudoku-solver-java.git
   cd sudoku-solver-java
   
2. Compile and run the program:
javac SudokuSolver.java
java SudokuSolver

3. The program will:
Solve the hardcoded Sudoku board in the main method.
Print the solved board in the console.

🖥 Example Input

5 3 . . 7 . . . .
6 . . 1 9 5 . . .
. 9 8 . . . . 6 .
8 . . . 6 . . . 3
4 . . 8 . 3 . . 1
7 . . . 2 . . . 6
. 6 . . . . 2 8 .
. . . 4 1 9 . . 5
. . . . 8 . . 7 9

✅ Example Output

5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
1 9 8 3 4 2 5 6 7
8 5 9 7 6 1 4 2 3
4 2 6 8 5 3 7 9 1
7 1 3 9 2 4 8 5 6
9 6 1 5 3 7 2 8 4
2 8 7 4 1 9 6 3 5
3 4 5 2 8 6 1 7 9

🧠 Algorithm Complexity
Time Complexity: O(9^(n*n)) in the worst case, but backtracking prunes many possibilities.
Space Complexity: O(1) (board modified in place, only recursion stack used).

📜 License

This project is licensed under the MIT License – feel free to use, modify, and share.

Author: Kushagra Pandey
