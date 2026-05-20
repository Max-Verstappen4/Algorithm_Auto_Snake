# Snake Game

The snake game played by two algorithms competing against each other.

## Overview

Two exact same algorithms competing to eat the most apple possible.

## Features

- **Real-time Gameplay**: Smooth snake movement with adjustable speed
- **Performance Metrics**: Displays CPU time and total number of movements after each game
- **Terminal Graphics**: Visual representation of the game board with borders, snake, and apples

## Compilation

To compile the program, use the following command:

```bash
gcc snake.c -o snake -lm
```

**Note**: The `-lm` flag is required to link the math library.

## Execution

Run the compiled program:

```bash
./snake
```

## Game Board

- **Board Size**: 80×40 characters
- **#** = Border
- **1 - 2** = Snake head
- **X** = Snake body
- **6** = Apple
- (space) = Empty space

## Code Structure

### Constants

```c
TAILLE              // Initial snake size (10 segments)
LARGEUR_PLATEAU    // Board width (80)
HAUTEUR_PLATEAU    // Board height (40)
X_INITIAL, Y_INITIAL // Starting position (40, 20)
NB_POMMES          // Apples to eat to win (10)
ATTENTE            // Delay between movements (200000 microseconds)
```

### Main Functions

- `initPlateau()` - Initialize the game board
- `dessinerPlateau()` - Render the board to the screen
- `ajouterPomme()` - Place an apple on the board
- `dessinerSerpent()` - Draw the snake
- `progresser()` - Update snake position and check collisions

## Example Session

```
$ gcc snake.c -o snake -lm
$ ./snake
[Game runs...]
Temps CPU = 0.095 secondes
Nombres de mouvements du serpent 1: 255
Nombres de mouvements du serpent 2: 260
Nombres de pommes mangé par le serpent 1: 6
Nombres de pommes mangé par le serpent 2: 4
```

## System Requirements

- A Unix-like system (Linux, macOS, WSL)
- GCC compiler
- Terminal support for `termios` (POSIX terminal control)

## Dependencies

- Standard C library (`stdio.h`, `stdlib.h`)
- POSIX libraries (`unistd.h`, `fcntl.h`, `termios.h`)
- Math library (`math.h`)
- Time library (`time.h`)

## Notes

- The game requires a terminal with at least 80×40 character display
- Input is non-echoing for a better gaming experience
- The snake's default speed can be adjusted via the `ATTENTE` constant