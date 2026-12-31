# Map

**Status:** demo of a future idea, not to build. Walking, the dark, obstacles and tools are not in the rules yet. Every number and effect here is a sample.

**Canvas:** [Mystery game: map screen](https://claude.ai/artifact/SPnN2Az5EuRBjR2CRnYq3q), private to its owner. The first picture can be played; in it, the turns of the others are skipped. The same files are in [`canvas/`](canvas/), and each picture is in [`pictures/`](pictures/) with the same name. The PNG files do not show movement.

**At a glance:** [small](small.png) and [wide](wide.png), both with the light and a spot picked.

## Purpose

One person explores a dark map to reach one of 7 spots. They choose where to go with one touch, also on a small screen, and look for a tool that shows the obstacles on the way.

## What is shown

From top to bottom, on a small screen:

1. **Top line.** Back to the match, what is happening now, such as "Your turn", the seconds left if there is a time limit, and the button that changes the view.
2. **Map.** From edge to edge, 13 squares wide and 20 high.
3. **Action area.** Always at the bottom, in reach of the thumb: what is picked, how far it is, the tool you hold, and one main action.

### On the map

| Thing | Seen in the dark | How it looks, besides colour |
|---|---|---|
| Spot | Always | A medieval castle with lit windows. It fills a place of 3 × 3 squares, and its number is in a square on the front |
| Player | Always | A number in a circle. Yours is filled |
| Tool | Always | A drawing of a torch (the light) or a magnifying glass, on a pale tile, with no number |
| Obstacle | Only after you discover it | A whole dragon, seen from the side, with horns, wings and a tail. It stands on its square and is taller than it |
| Path | Always | Filled dots for this turn, hollow dots for later turns. Dashes join them in the dark |

**Terrain.** Grass, trees, hills, rocks and a stream cover the whole map. They are only scenery: they never stop a walk, and never tell where an obstacle is.

**Dragons move.** On a lit square a dragon is awake: it flaps its wings, sways its tail, moves its head and blinks. On an explored square it is still and paler, because you do not see it now. The one that stopped you also breathes fire. All of them are still if the person asked for less movement.

**Light and dark.** The terrain is the same everywhere; the night over it changes.

| Square | How it looks |
|---|---|
| **Lit**, you see it now | Full colours, a warm glow around you, and a clear grid |
| **Explored**, you saw it before | Half dark, with a faint grid |
| **Dark**, you never saw it | Deep blue night. The terrain is a shadow, with thin mist, and there is no grid |

The edge between them is soft, like fog, and the night is deeper at the corners of the map. The near view adds a faint grid everywhere, so a person sees which square they touch.

### What stays hidden

- An obstacle you did not discover is never drawn or hinted. The path crosses it like any dark square.
- What the other players discovered, and the tools they hold, never appear.

## Two views

| View | What it shows | What a touch does |
|---|---|---|
| **Far**, the first one | The whole map. Each square is 30 px | Anywhere in the place of a spot, 90 × 90 px, picks that spot. Anywhere else opens the near view there |
| **Near** | A part of the map. Each square is 60 px. Drag to look around | Picks exactly that square, also one beside a spot |

- The places of two spots never overlap, so a touch never has two meanings.
- The button on the top line changes the view, and the picked square stays picked.

## Actions

**Walk.**

- Touch a spot or a square to pick it. Touch another to change it.
- The action area says "Spot 4", "14 squares away, 4 turns" and "5 dark squares on the way". A square that is not a spot is named by its place: "Row 6, column 9".
- **Walk 4 squares** is the main action. It is off until something is picked. After the walk, the target stays picked for the next turn.
- The path goes around the obstacles you know, and around the other players.
- The walk follows the path that was shown when it started. What you see on the way changes only the next path.

**Take a tool.** End a walk on its square. The action area offers **Take the light** or **Take the magnifying glass**, and **Leave it**. You hold one tool at a time: taking another leaves the first one there.

| You hold | What it does |
|---|---|
| Nothing | You see 1 square around you, so an obstacle appears only when you are beside it |
| Light | You see 3 squares around you, on each step of the walk |
| Magnifying glass | **Check a place**, beside the main action: touch anywhere on the far view to see the 3 × 3 squares there. Once per turn, before you walk |

**Meet an obstacle.** The walk stops on the square before it, and the rest of the walk is lost. The obstacle stays visible. Nobody is Eliminated by the map.

## States

| State | What the person sees |
|---|---|
| Loading | The top line and an empty dark map, with "Preparing the map" |
| Your turn, nothing picked | "Touch a place to go", and the main action is off |
| Spot picked | A thick outline around the castle, with a check mark and its number filled, and the path leads to it |
| Square picked | The near view, with a thick outline and a check mark on the square |
| Tool found | The name of the tool, what it does in one line, and the choice to take it |
| Walking | The circle moves one square at a time, and the squares around it become lit |
| Obstacle | "A dragon stopped you". That dragon breathes fire, and its square has a white outline |
| At a spot | "You are at spot 4" |
| Waiting for others | "Waiting for Player 2". The map can be looked at, but nothing can be picked |
| Time running out | The seconds left get bigger, with "Little time left" |
| Time over | "Your time is over. You stay where you are" |
| Reconnecting | "Reconnecting" over the map, which stays visible, and the actions are off |

The match screen shows how a match ends. If the person asked for less movement, a walk shows only its last square.

## Sizes

- **Short phone:** the squares get smaller until the whole map fits on the far view. The place of a spot is never less than 48 px, and the near view does not change.
- **Wide screen, 1280:** the map is on the left. The players and the action area are on the right. Each square is 36 px on the far view and 60 px on the near one. Both views stay, and nothing else is added.

## How to open it

From a **Map** button on the match screen. That button is part of this idea, so it is not drawn on the match screen.

## Example used in the pictures

8 players. The person is Player 1, and Player 5 is Eliminated. There are 7 spots, one light and one magnifying glass, and a walk of 4 squares per turn.

## Open, for the rules

- What a player does at a spot, and why they go there.
- Whether walking takes the whole main turn, or comes before a guess.
- Whether two players can be on one square, or see each other in the dark.
