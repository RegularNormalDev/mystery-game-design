# CLAUDE.md

## Purpose

How the mystery game looks, for any app: web, desktop or mobile. The rules of the game are in `RegularNormalDev/mystery-game-prototype`. The apps build what is here.

## Agnostic

- Name no framework, component library or platform: no React, no CSS classes, no Tauri or Capacitor.
- A screen is complete only when someone could build it from its description and its pictures, in any technology.
- No game rules here. Describe what a person sees and does, not how the game decides.
- Use the prototype's words, exactly as in its [vocabulary.md](https://github.com/RegularNormalDev/mystery-game-prototype/blob/main/vocabulary.md): Global Item Set, Player Set, Final Answer Set. To check a rule, read the prototype in a temporary clone.

## Design rules

- **Small screen first:** draw every screen at 390 × 844 first, then a wide version at 1280. Nothing important may exist only in the wide one.
- **Minimalist:** one main action per screen, few colours, no decoration without a purpose. If something can go, it goes.
- **Easy to use:** touch targets of at least 44 px, text contrast of at least 4.5:1, and never colour alone to tell things apart.
- **Consistent:** use only values from `tokens.json`. Add a new value there first, with its reason.
- **Every state:** draw or describe loading, empty, error, waiting for others, time running out and the end, when the screen has them.
- **Never reveal a hidden set.** What another player holds is shown as hidden, also in examples.

## Files

- `screens/<name>/screen.md`: the purpose, what is shown, the states, the actions, what changes on a wide screen, and the link to the canvas.
- `screens/<name>/canvas/`: every file of the canvas, as it is on claude.ai.
- `screens/<name>/small.png` and `wide.png`: the screen at a glance, exported from the canvas.
- A big screen, such as `match`, is split. `screen.md` keeps the purpose, the links and what is true everywhere, and beside it are:
  - `parts/`: how each piece looks and what it does.
  - `moments/`: what the person sees and can do, step by step. A moment says only what changes in the parts, and links to them.
  - `sizes.md`: large games, short phones and the wide screen.
  - `pictures/`: one PNG for each picture of the canvas, with the same name.
- A small screen stays in one `screen.md`, with a `pictures/` folder only for states that `small.png` and `wide.png` do not show. Split it only when it is hard to find things in it.
- Each fact is written in one file only; the others link to it.
- Never add folders inside `canvas/`: it must match claude.ai.
- **Ideas and demos,** such as art or a map, are never in `develop` or `main`: the apps would build them. Each has its own `feature/<name>` branch, with no pull request until the user wants to build it. Each also has its own canvas: never draw an idea on the canvas of a real screen.
- `tokens.json`: plain values under `color`, `font`, `space`, `radius` and `motion`, each with a name that says its use, such as `color.text`, not `color.darkBlue`.
- `assets/`: only art, icons and fonts that may be published, each with its source and licence in `assets/README.md`. This repository is public.

## Drawing a screen

1. Write `screen.md` first, short, and let the user agree with it.
2. Draw it with `/design`, one canvas per screen. Revise that canvas; do not start another one.
3. Give the user the link and wait. They comment and edit in the browser.
4. When they approve, read the canvas again, because they may have changed it. Save its files here, update the description, `tokens.json` and the pictures, and ask the user for the exported PNG files if you cannot make them.
5. Open a pull request into `develop`.

The canvas is where a screen is drawn, and this repository is what the apps follow. When they differ, the last version merged here wins.

## Git flow

- `main` holds released designs: the apps follow it. `develop` integrates finished work. Never commit directly to either: GitHub refuses it.
- Branch from `develop`: `feature/<name>` for new work, `bugfix/<name>` for fixes.
- Push the branch and open a pull request into `develop`. The user merges it, always with a merge commit. Never merge it yourself.
- Release only when the user asks: a pull request from `develop` into `main`.
- There is no AI review in this repository.
- A missing or unclear rule of the game is an issue in `mystery-game-prototype`, with the label `loophole`. Stop and tell the user.
- Write short, plain English.
