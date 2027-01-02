# mystery-game-design

How the mystery game looks, for any app. It names no framework, as the [prototype](https://github.com/RegularNormalDev/mystery-game-prototype) names no language: the prototype says how the game works, and this repository says how it looks.

**Drawn so far:** [Home](screens/home/screen.md), [New match](screens/new-match/screen.md) and the [match screen](screens/match/screen.md).

| Path | What it is |
|---|---|
| `screens/<name>/screen.md` | What the screen shows, its states and what a person can do |
| `screens/<name>/canvas/` | The canvas files from Claude Design: the picture of that description |
| `screens/<name>/small.png`, `wide.png` | The screen at a glance |
| `screens/<name>/pictures/` | The other states, one picture each |
| `screens/<name>/parts/`, `moments/` | Only in a big screen: each piece, and each step. `screen.md` links to them |
| `tokens.json` | Colours, fonts and spacing, as plain values |
| `assets/` | Art and icons that may be published |

## Use it in an app

Link this repository as a submodule that follows `main`, and never change it from the app. Build each screen from `screen.md`, the files it links to and their pictures, and turn `tokens.json` into the format of your app. The canvas files are HTML, but only a reference: do not import or copy their code.

If a design is unclear or misses a state, open an issue here.

## Draw

Start Claude Code in this repository and use `/design`. [CLAUDE.md](CLAUDE.md) has the design rules and the steps.
