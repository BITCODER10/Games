# Games — Tic-Tac-Toe in C

A two-player console **Tic-Tac-Toe** game written in C (`main.c`). Players take turns entering board positions (`1`–`9`) to place `x` (Player 1) and `0` (Player 2) on a 3×3 grid until one player achieves three in a row or all 9 turns are completed.

## Program Flow

```mermaid
flowchart TD
    Start(["Start: main()"]) --> Names["Prompt for Player1 and Player2 names"]
    Names --> Layout["Call matrix_layout() to show positions 1-9"]
    Layout --> LoopCheck{"count <= 9?"}

    LoopCheck -- No --> GameOver["Print thank you message & GAME OVER"]
    GameOver --> End(["End"])

    LoopCheck -- Yes --> P1["Call Player1Plays()"]
    P1 --> P1Input["Read Player1 choice (1-9)"]
    P1Input --> P1Empty{"Chosen cell == ' '?"}
    P1Empty -- No --> P1Warn["Print cell already consumed"] --> P1
    P1Empty -- Yes --> P1Mark["Set cell = 'x', increment count"]
    P1Mark --> P1Board["Call ThreeByThree() to print board"]
    P1Board --> P1Win["Call winner() to check 8 win lines"]
    P1Win --> P1Won{"Winner found?"}
    P1Won -- Yes --> P1Announce["Print Player1 is winner, set count = 10"] --> LoopCheck
    P1Won -- No --> P2Check{"count <= 9?"}

    P2Check -- No --> LoopCheck
    P2Check -- Yes --> P2["Call Player2Plays()"]
    P2 --> P2Input["Read Player2 choice (1-9)"]
    P2Input --> P2Empty{"Chosen cell == ' '?"}
    P2Empty -- No --> P2Warn["Print cell already consumed"] --> P2
    P2Empty -- Yes --> P2Mark["Set cell = '0', increment count"]
    P2Mark --> P2Board["Call ThreeByThree() to print board"]
    P2Board --> P2Win["Call winner() to check 8 win lines"]
    P2Win --> P2Won{"Winner found?"}
    P2Won -- Yes --> P2Announce["Print Player2 is winner, set count = 10"] --> LoopCheck
    P2Won -- No --> LoopCheck
```

## Code Analysis (`main.c`)

- **Global State**:
  - `count`: Turn counter initialized to `1`; set to `10` when a winner is detected to terminate the game loop.
  - `a` through `i`: Nine `char` variables initialized to `' '` representing the 3×3 board cells (`1`–`9`).
  - `Player1[10]`, `Player2[10]`: Character arrays storing the two players' names.
- **Functions**:
  - `matrix_layout()`: Displays the initial 1–9 position reference grid.
  - `Player1Plays()` / `Player2Plays()`: Reads the player's cell choice (`1`–`9`), validates that the cell is empty (`' '`)—recursively re-prompting if occupied—marks `'x'` or `'0'`, increments `count`, and calls `ThreeByThree()`.
  - `ThreeByThree(...)`: Renders the current 3×3 board and invokes `winner()`.
  - `winner()`: Evaluates all 8 winning lines (3 rows, 3 columns, 2 diagonals) for `'x'` or `'0'`, prints the winner, and sets `count = 10`.
  - `main()`: Reads player names, prints the layout guide, runs the `while (count <= 9)` turn loop, and prints the final `GAME OVER` message.
- **Note on Legacy C Syntax**: `main.c` uses pre-C99 conventions (implicit `ThreeByThree` declaration before its `void` definition, K&R-style parameter list in `ThreeByThree`, and `return;` inside `int winner()`). Modern compilers such as Apple Clang reject these by default unless compiled with compatibility flags or updated prototypes.

## Compilation & Execution

Using a C89-compatible compiler (or after adding a forward declaration for `ThreeByThree` and `void winner()`):

```bash
gcc main.c -o ttt_game
./ttt_game
```

## Gameplay Screenshot

![Tic-Tac-Toe Gameplay Screenshot](screenshot.png)

