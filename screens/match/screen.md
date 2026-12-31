# Match

**Status:** approved.

**Canvas:** [Mystery game: match screen](https://claude.ai/artifact/XVqLTGLiZRERBAKmJtuhKF), private to its owner. The same files are in [`canvas/`](canvas/), and each picture is in [`pictures/`](pictures/) with the same name.

**At a glance:** [small](small.png) and [wide](wide.png), both on your turn with the items picked.

## Purpose

One person plays a whole match against other players, who can be bots or people online. They see what they know, and choose their next move by touching items instead of typing.

## Parts

What each piece looks like and does. From top to bottom, on a small screen:

1. [Turn line](parts/turn-line.md): what is happening now, and the time left.
2. [Players](parts/players.md): everyone in the match, in turn order.
3. [Latest turn](parts/latest-turn.md): who did what, and the way to all the turns.
4. [Items](parts/items.md): the Global Item Set, as numbered tiles.
5. [Action area](parts/action-area.md): what the person can do now, in reach of the thumb.

## Moments

What the person sees and can do, step by step. Each one says only what changes in the parts.

1. [Start](moments/start.md): loading, cannot start and welcome.
2. [Your turn](moments/your-turn.md): picking items, a guess and a Final Answer.
3. [Respond](moments/respond.md): showing an item, or skipping.
4. [Waiting](moments/waiting.md): following the others.
5. [Problems](moments/problems.md): time running out, time over, move refused and reconnecting.
6. [End](moments/end.md): Eliminated, and how the match ends.

## Other files

- [Sizes](sizes.md): large games, short phones and the wide screen.
- [Future](future.md): ideas for art and a map. Not to build.

## What stays hidden

- When a player shows an item to someone else, the text is "Player 4 shows an item", with no number and no hint.
- The Final Answer Set appears only when there is a winner.
- The Player Sets of the others and the Remaining Item Set never appear.

## Example used in the pictures

10 items, 4 players, a Final Answer Set of 3 and a Player Set of 1. The person is Player 1 and holds 3. Player 4 has shown them 6. The others are bots, and one more picture has people online, with names. The large game has its own example, in [Sizes](sizes.md).

## Not here

The home menu, settings, How to play, personal notes on tiles, inviting people, the waiting room and chat. A map, walking and pictures of items may come later, and are not in the rules yet.

## Open

- What happens to a player who leaves or loses the connection is not in the rules yet: [issue 8](https://github.com/RegularNormalDev/mystery-game-prototype/issues/8) of the prototype. Until then, that state is not drawn, and **Leave** is offered only to an Eliminated player.
- **Play again** with people online may need everyone to agree. It is decided with the waiting room.
