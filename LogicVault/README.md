# LogicVault

LogicVault is a beginner-friendly, text-based Python escape room. Escape by completing four challenges in order: a prime-number question, Fibonacci sequence, right-triangle choice, and a file-based word puzzle.

## Run the game

1. Install Python 3 (no extra packages are needed).
2. Open a terminal in this `LogicVault` folder.
3. Run:

```bash
python main.py
```

Type `quit` during any room to leave without saving a score.

## Files

- `main.py` contains the menu, game flow, timer, results, and leaderboard functions.
- `rooms.py` contains the question-generation and puzzle helper functions.
- `player.py` contains the `Player` class, which tracks penalties and final escape time.
- `clues.txt` supplies the words for Room 4. `vault` is deliberately the only word that occurs three times.
- `leaderboard.txt` is where completed scores are saved as name, time, and date.

## Main concepts demonstrated

The project uses variables, input/output, conditions, loops, functions, lists, tuples, dictionaries, a class, modules, `random`, `time`, `datetime`, file handling, and exception handling. Each wrong or invalid room answer adds 10 seconds to the final escape time.

## Sample room output

```text
ROOM 1 - PRIME DOOR
Enter the next prime number after 23: 29
Correct! The Prime Door opens.

ROOM 2 - FIBONACCI LOCK
Sequence: 1, 1, 2, 3, 5, 8, ?
Enter the missing next number: 13

ROOM 3 - TRIANGLE GATE
A. (2, 3, 4)
B. (6, 8, 10)
C. (5, 5, 5)
Which option is a right-angled triangle? B

ROOM 4 - SECRET FILE
Words in the secret file:
key, lantern, vault, mirror, compass, vault, map, telescope, vault
Which word appears exactly three times? vault
```
