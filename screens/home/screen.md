# Home

**Status:** approved.

**Canvas:** [Mystery game: home screen](https://claude.ai/artifact/E75KMn2PvqYKgPToAmXUmp), private to its owner. The same files are in [`canvas/`](canvas/).

**At a glance:** [small](small.png) and [wide](wide.png).

## Purpose

The first screen of the game. It welcomes the person and says what the game is. A person starts a match from here, and comes back here when a match ends.

## What is shown

From top to bottom, on a small screen:

1. **Name.** "Mystery game", as plain text. A logo can take its place later.
2. **Welcome message.** "Welcome. Find the hidden Final Answer Set before the other players do." Then "Play starts the complete game." and "New to it? How to play explains each action, and lets you practice one at a time."
3. **Actions.** At the bottom, in reach of the thumb.

### The message appears letter by letter

- It is typed out when the game opens, at the speed chosen in Settings. Coming back from another screen shows it at once.
- Nothing moves while it is typed: its whole space is kept from the start.
- It never makes a person wait. Every button works from the start, and a touch on the message shows all of it.
- A screen reader gets the whole message at once.

<img src="pictures/Message-appearing.png" width="240" alt="The message appears">

## Actions

- **Play** is the main action. It opens New match, where the person chooses the settings of the match and starts.
- **How to play** and **Settings** are below it, quieter.

New match and How to play are not drawn yet. Until New match exists, **Play** starts a match with the default settings. An app shows the **How to play** button, and the line of the message about it, only when that screen exists.

## Settings

**Settings** opens over Home, from the bottom. It has one choice, **Animation**: "How fast text appears, here and in a match."

| Choice | The message, and the turns in a match |
|---|---|
| Off | Everything appears at once |
| Slow | Twice as slow as Normal |
| Normal | `motion.letter` between letters, and `motion.lineDelay` between the lines of a turn |
| Fast | Twice as fast as Normal |

- The chosen one has a thick border and a check mark.
- A touch changes it at once. **Done** closes Settings, and after a change the message is typed again, so the person sees the new speed.
- It starts at Normal, or at Off if the person asked their device for less movement. They can still choose another one.
- The choice is kept for the next time.

<img src="pictures/Settings.png" width="240" alt="Settings, open">

## States

| State | What the person sees |
|---|---|
| Message appearing | The first letters of the message, with every button ready |
| Ready | The whole message |
| Settings open | The choice of animation, over the screen |

Home needs no connection and shows no list, so it has no loading, empty or error state. If a match cannot start, the match screen says why: see [Start](../match/moments/start.md#cannot-start).

## Wide screen

The same things, in one narrow column in the centre. Settings opens in the centre too. Nothing is added.

## Not here

- Playing with people online: inviting them and the waiting room are not designed yet.
- Going on with an earlier match: the game cannot save one yet.
- An account, a profile, news and sound.
- Turning colour or emoji off: the design has no emoji, and nothing is told by colour alone.
