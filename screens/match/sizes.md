# Sizes

The parts and moments describe a small game on a small screen. This file says what changes with more items, a shorter phone or a wide screen.

## Large games

The largest game drawn has 8 players and 30 items. On a small screen, every item is visible at once: nothing scrolls and nothing is on another page.

The screen makes room one step at a time, and stops as soon as every tile fits:

1. Tiles of the normal height, 4 in a row, with the latest turn open. The 10 items of the other pictures fit this way.
2. Tiles of 64 px, 6 in a row, with the latest turn folded.
3. On a short phone, tiles of 48 px with a smaller number, a lower action area, and less space above and below each part. The players have no picture, only the text.

The size is chosen when the match starts, and changes only if the screen does.

With 6 in a row, the check mark is on the corner of the tile, so no mark touches the number. Every other mark stays the same.

<img src="pictures/Large-game.png" width="240" alt="Large game: 8 players, 30 items"> <img src="pictures/Large-game-short.png" width="240" alt="Large game on a short phone">

### When a part is open

In a large game, the open [latest turn](parts/latest-turn.md) or [list of players](parts/players.md#list-of-players) ends right after its text, covers the tiles behind it, and moves nothing. The latest turn grows when a new response appears. Another touch closes it. Only one is open at a time.

- **Waiting for others:** the latest turn is open by itself, because the tiles cannot be picked. It folds when you must act.
- **Responding:** both are folded, so the guessed tiles are visible.

<img src="pictures/Large-game-waiting.png" width="240" alt="Large game: waiting, latest turn open">

## Wide screen

- Two columns: the tiles and the action area on the left, the players and all the turns on the right.
- The turns are always open, so **All turns** is not needed. Nothing else is added.
- Each player has a box with the position, the name and the status, and no picture.
- The tiles are 5 in a row. In a large game nothing folds: the tiles get lower until all of them fit.

<img src="pictures/Wide-your-turn.png" width="640" alt="Wide: your turn, ready">

<img src="pictures/Wide-respond.png" width="640" alt="Wide: responding">

<img src="pictures/Wide-you-won.png" width="640" alt="Wide: you won">
