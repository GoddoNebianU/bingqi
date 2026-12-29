# Bingqi

[简体中文](README.md)

Bingqi is a two-player strategy game on a 6×6 board. Reduce your opponent to one piece or force them to repeat the same move five times to win.

![Starting position with Black to move](screenshots/board-en.png)

The screenshot translates the controls and uses S for soldier (兵), C for chariot (车) and H for horse (马). The game uses Chinese piece labels.

## Start a game

Serve this directory with `python -m http.server 8000 --bind 127.0.0.1` and open [the game](http://127.0.0.1:8000). Use the board editor to arrange four soldiers, two chariots and two horses in your half of the central 4×4 square. Black moves first. Each player moves two pieces per turn.

## Movement and capture

- A soldier moves one square horizontally or vertically.
- A horse moves one square in any of the eight directions.
- A chariot takes two orthogonal steps. It may spend a step pushing an adjacent enemy one square directly away if the destination is empty and on the board.

Each piece has up to four liberties, one in each orthogonal direction. Friendly pieces connected along these directions share liberties. An enemy piece or the board edge blocks a liberty. Remove a piece or connected group when it has no liberties left.

[License](LICENSE)
