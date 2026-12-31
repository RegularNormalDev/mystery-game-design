# Match

**Status:** approved. The changes for small screens and large games are new, and wait for approval.

**Canvas:** [Mystery game: match screen](https://claude.ai/artifact/XVqLTGLiZRERBAKmJtuhKF), private to its owner. The same files are in [`canvas/`](canvas/).

**At a glance:** [small](small.png) and [wide](wide.png), both on your turn with the items picked.

## Purpose

One person plays a whole match against other players, who can be bots or people online. They see what they know, and choose their next move by touching items instead of typing.

## What is shown

From top to bottom, on a small screen:

1. **Turn line.** What is happening now: "Your turn", "Respond to Player 4" or "Waiting for Player 2". With a time limit, the seconds left of whoever must act are beside it.
2. **Players.** One row, in turn order. Each player has a picture, and under it the position and the name, "You" or "Bot". A long name is cut with "…"; the position is never cut. The player who must act has a thick border. An Eliminated player stays, crossed out. A touch on the row opens the list of players.
3. **Latest turn.** Who did what, and each response in order: "Player 1 guesses 5 6 7", "Player 2 skips", "Player 4 shows 6". **All turns** opens the earlier ones, newest first. It is open when there is room; an arrow folds it to two lines.
4. **Global Item Set.** Every item as a numbered tile, in order. The tiles rest on the action area, so they stay in place when the latest turn gets longer.
5. **Action area.** Always at the bottom, in reach of the thumb. It changes with the moment.

### Tiles

| Tile | Meaning | How it differs, besides colour |
|---|---|---|
| Plain | Nothing is known about it | Number only |
| Yours | In your Player Set | The word "Yours" |
| Shown to you | A player showed it to your guess | The player, such as "P4" |
| Picked | Part of the move you are making | Thick border and a check mark |

- A tile can be picked and also be yours, or shown to you. Both marks stay visible.
- Every tile can be picked, also yours and those shown to you.
- The number sits in an area that a picture or a name can take later.

### What stays hidden

- When a player shows an item to someone else, the text is "Player 4 shows an item", with no number and no hint.
- The Final Answer Set appears only when there is a winner.
- The Player Sets of the others and the Remaining Item Set never appear.

## Actions

**On your turn.** The action area shows the picked items and how many are missing, such as "2 of 3".

- Touch a tile to pick it, and again to remove it. When enough are picked, the others cannot be picked until one is removed.
- **Guess** is the main action. **Final Answer** is beside it, quieter. Both are off until enough items are picked.
- **Final Answer** asks first: "Give 1 2 9 as your Final Answer? You can do this once. If it is incorrect, you are eliminated." The choices are **Give Final Answer** and **Go back**.

**When you respond.** The action area shows the guess and only the responses that are allowed.

- One button for each item you can show, such as **Show 4**.
- With none to show, the only button is **Skip**, and a line says "You hold none of these items".
- The tiles cannot be picked, and the guessed ones are outlined.

## States

| State | What the person sees |
|---|---|
| Loading | The layout with empty tiles, and "Preparing the match" |
| Cannot start | The reason, and **Try again** |
| Welcome | How many items are hidden, what a guess does, the risk of a Final Answer, and **Start**. If there is a Remaining Item Set, how many items it has and that nobody can show them |
| Your turn, nothing picked | "Pick 3 items", with both actions off |
| Your turn, ready | The picked items, with both actions on |
| Confirming a Final Answer | The question above, over the screen |
| Responding | The guess and the allowed responses |
| Waiting for others | "Waiting for Player 2", with their time left if there is a limit, and each response appears in order. A person can take much longer than a bot, so the screen always says who everyone is waiting for. The latest turn is open. The action area is empty but keeps its height, so nothing jumps |
| Nobody showed an item | "Nobody showed an item", as the last line of that turn. Two responses share a line, so it fits |
| Time running out | In the last 10 seconds, the seconds are larger and have the word "left" |
| Time over | "Time is up", then what happened: the turn was lost, or a response was given for you |
| Move refused | The reason, above the actions. The picked items stay |
| Eliminated | "Incorrect. You are eliminated", then the person can watch the rest of the match, or **Leave** |
| Reconnecting | "Reconnecting", with the last known screen still visible and every action off. When the connection is back, the screen shows the match as it is now |
| End, you won | "You won", the Final Answer Set and **Play again** |
| End, another player won | "Player 3 won", the Final Answer Set and **Play again** |
| End, last player left | The same, with "the last player left, without a Final Answer". The winner may be you |

At the end, **All turns** still opens, so the person can read how the match went.

## Movement

Turns of the others appear line by line, so the person can follow them. A touch shows at once all that has already happened; it never hurries a player. If the person asked their device for less movement, lines appear without animation.

## Large games

The largest game drawn has 8 players and 30 items. On a small screen, every item is visible at once: nothing scrolls and nothing is on another page.

The screen makes room one step at a time, and stops as soon as every tile fits:

1. Tiles of the normal height, 4 in a row, with the latest turn open. The 10 items of the other pictures fit this way.
2. Tiles of 64 px, 6 in a row, with the latest turn folded.
3. On a short phone, tiles of 48 px with a smaller number, a lower action area, and less space above and below each part.

The size is chosen when the match starts, and changes only if the screen does.

**Players.** The row shows 6 boxes at most, so each has room for a picture.

- You are always in the first box, with a line after it.
- The other 5 are in turn order, and end with the player who must act. On your turn, they end with the player before you.
- When the turn passes, the boxes slide by one. A person can also slide them by hand to see the others; they go back when the turn passes.
- A touch on the row opens the list of every player in turn order, over the tiles, each with a bigger picture, the full name and the status.
- Until there are pictures, a person and a bot each have a simple icon. On a short phone there is no picture, only the text.

**Latest turn, folded.** Two lines: the guess, and the last response, such as "Player 7 shows an item". A touch opens every response, with **All turns**.

Both have an arrow that points down, or up when open.

**When one is open** in a large game, it ends right after its text, covers the tiles behind it, and moves nothing. It grows when a new response appears. Another touch closes it. Only one is open at a time.

- **Waiting for others:** the latest turn is open by itself, because the tiles cannot be picked. It folds when you must act.
- **Responding:** both are folded, so the guessed tiles are visible.

**Tiles.** Every mark stays: "Yours", the player such as "P4", the thick border and the check mark. With 6 in a row, the check mark is on the corner of the tile, so no mark touches the number. If items have a short text, it is under the number and cut with "…"; the action area shows it whole when the item is picked.

**Wide screen.** Nothing folds. The tiles get lower until all of them fit.

## Wide screen

- Two columns: the tiles and the action area on the left, the players and all the turns on the right.
- The turns are always open, so **All turns** is not needed. Nothing else is added.

## Example used in the picture

10 items, 4 players, a Final Answer Set of 3 and a Player Set of 1. The person is Player 1 and holds 3. Player 4 has shown them 6. The others are bots, and one more picture has people online, with names.

## Future: art on items, and a map

Today an item is only a number, and there is no map. The pictures whose names start with "Future" on the canvas are ideas to compare, not something to build. Their drawings are samples.

1. **Icon:** a simple icon and the number on each tile. A picked item shows bigger in the action area, with its name. All 30 items stay visible.
2. **Full art:** the art, the number and the name on each tile, 4 in a row. The tiles scroll, so a picked item can be out of sight; the action area still names it.

In these two, "yours" and the player who showed an item are a small label on the corner of the tile.

The next three show a map in place of the items, for a possible action to walk. Two tabs, or a drag to the side, change between the map and the items. A button zooms in and out, and zoomed out the whole map fits.

3. **Map:** a person touches a square to walk to it.
4. **Target:** a person touches any square, also a far one, and walks toward it over several turns.
5. **Numbered spots:** the target is one of a few numbered spots, chosen with buttons under the map. The map is only to look at. Spots are squares and players are circles, because both have numbers.

The size of the map, the spots and the squares per turn are samples: walking is not in the rules yet.

## Not here

The home menu, settings, How to play, personal notes on tiles, inviting people, the waiting room and chat. A map, walking and pictures of items may come later, and are not in the rules yet.

## Open

- What happens to a player who leaves or loses the connection is not in the rules yet: [issue 8](https://github.com/RegularNormalDev/mystery-game-prototype/issues/8) of the prototype. Until then, that state is not drawn, and **Leave** is offered only to an Eliminated player.
- **Play again** with people online may need everyone to agree. It is decided with the waiting room.
