# New match

**Status:** approved.

**Canvas:** [Mystery game: new match screen](https://claude.ai/artifact/1oyLBgipkxhyDEgzZcg1md), private to its owner. The same files are in [`canvas/`](canvas/).

**At a glance:** [small](small.png) and [wide](wide.png).

## Purpose

A person sees the settings of the next match, changes them if they want, and starts it. **Play** on [Home](../home/screen.md) opens it.

## What is shown

From top to bottom, on a small screen:

1. **Top line.** "New match", and **Back**, which goes to Home.
2. **Settings,** in three groups.
3. **Action area.** **Ready**, in reach of the thumb. It opens the match, which begins with its [Welcome](../match/moments/start.md#welcome).

The top line and the action area stay in place. Game and You are visible at once; Testing is below them, and the settings scroll to it.

### Settings

| Group | Setting | Control | Values | At first |
|---|---|---|---|---|
| Game | Global Item Set | Slider | 3 to 30 items | 10 |
| Game | Players | Slider | 2 to 8, with "you and 3 bots" | 4 |
| Game | Final Answer Set | Slider | 1 to 6 items | 3 |
| Game | Player Set | Slider | 1 to 14 items each | 1 |
| You | Position | Slider | Random, then 1 to the number of players | Random |
| You | Turn time | Slider | Off, 2 minutes, 60, 30 or 15 seconds | Off |
| You | Response time | Slider | The same | Off |
| Testing | Seed | Number | Empty for Random, or 1 to 999999 | Random |
| Testing | Debug | Switch | Off or On | Off |

The largest values are what the match screen has room for, not rules of the game.

**Slider.** The name is on the left and the value on the right, above the line. The value changes while the finger moves. It stops only on whole values, and a touch on the line moves it there. With a keyboard, the arrows move it by one.

**Seed.** A slider cannot pick one number among 999999, so it is typed. "The same seed and settings play the same game again."

Under it is the seed of the last match, also when it was Random: "Last match: 48213", with **Use it**, which puts it in the field. Before the first match, the line is not there.

**Debug.** "Writes debug lines for testing, hidden sets included." The lines go to the log of the app. They never appear in the match, so the screen still hides what a player may not know.

<img src="pictures/Testing.png" width="240" alt="Scrolled down to Testing">

## What moves together

- **Players and Position.** Position never goes past the number of players. With fewer players, it moves down with them.
- **Turn time and Response time.** The turn is never shorter than the response. Moving one past the other takes it along.

Both moves are visible on the sliders. Nothing else changes by itself.

## States

| State | What the person sees |
|---|---|
| First settings | The values of the table, with **Ready** on |
| Changed | The new values, and **Reset** in the top line, which brings back the first ones |
| Cannot be played | The reason above **Ready**, which is off: "Not enough items for every set: 11 needed, 10 chosen." The sliders stay where the person put them |

<img src="pictures/Changed.png" width="240" alt="Changed settings">

<img src="pictures/Does-not-fit.png" width="240" alt="Settings that cannot be played">

There is no loading or empty state: everything is known when the screen opens.

The settings are kept for the next time, also for **Play again**. Seed, the last match and Debug are not: they go back to Random, nothing and Off when the app closes.

## Wide screen

Two columns: Game on the left, You and Testing on the right. Everything is visible, with **Ready** under them.

## Not here

- Playing with people online: every other player is a bot until inviting people is designed.
- A limit of main turns, and seeing all the sets at the end: the command line does not offer them for a whole match.
