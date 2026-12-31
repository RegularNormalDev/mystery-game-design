# Match

**Status:** approved.

**Canvas:** [Mystery game: match screen](https://claude.ai/artifact/XVqLTGLiZRERBAKmJtuhKF), private to its owner. The same files are in [`canvas/`](canvas/).

**At a glance:** [small](small.png) and [wide](wide.png), both on your turn with the items picked.

## Purpose

One person plays a whole match against other players, who can be bots or people online. They see what they know, and choose their next move by touching items instead of typing.

## What is shown

From top to bottom, on a small screen:

1. **Turn line.** What is happening now: "Your turn", "Respond to Player 4" or "Waiting for Player 2". With a time limit, the seconds left of whoever must act are beside it.
2. **Players.** One small mark per player, in turn order: the position, a name if the player has one, "You" on the person's own, "Bot" on each bot, and the status. A long name is cut with "…"; the position is never cut. The player who must act stands out. An Eliminated player stays in the row, crossed out.
3. **Latest turn.** Who did what, and each response in order: "Player 1 guesses 5 6 7", "Player 2 skips", "Player 4 shows 6". **All turns** opens the earlier ones, newest first.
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
| Waiting for others | "Waiting for Player 2", with their time left if there is a limit, and each response appears in order. A person can take much longer than a bot, so the screen always says who everyone is waiting for. The action area is empty but keeps its height, so nothing jumps |
| Nobody showed an item | "Nobody showed an item", as the last line of that turn |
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

- With 8 players, the players take two rows.
- With many items, only the tiles scroll. The turn line and the action area stay in place.

## Wide screen

- Two columns: the tiles and the action area on the left, the players and all the turns on the right.
- The turns are always open, so **All turns** is not needed. Nothing else is added.

## Example used in the picture

10 items, 4 players, a Final Answer Set of 3 and a Player Set of 1. The person is Player 1 and holds 3. Player 4 has shown them 6. The others are bots, and one more picture has people online, with names.

## Not here

The home menu, settings, How to play, personal notes on tiles, inviting people, the waiting room and chat.

## Open

- What happens to a player who leaves or loses the connection is not in the rules yet: [issue 8](https://github.com/RegularNormalDev/mystery-game-prototype/issues/8) of the prototype. Until then, that state is not drawn, and **Leave** is offered only to an Eliminated player.
- **Play again** with people online may need everyone to agree. It is decided with the waiting room.
