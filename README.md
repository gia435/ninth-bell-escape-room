# ninth-bell-escape-room

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/gia435/ninth-bell-escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/gia435/ninth-bell-escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**The Ninth Bell** is an original escape room game. Midnight in a clockmaker's
workshop: a **keypad safe**, an **iron cabinet** and a **chained exit door with
a symbol dial** stand between you and dawn. Every clue is hidden in plain
sight — the safe remembers the hour the grandfather clock stopped, and the door
dial turns as the painting shows.

- 🔐 **Three locks, one room** — a 4-digit keypad safe, an iron cabinet opened
  by the key inside it, and a chained door needing a golden key *and* the
  right symbol order (☾ ★ ♪).
- 🕰 **A living workshop** — one hand-painted canvas room: bookshelf, stopped
  grandfather clock with pendulum, moonlit arched window, clue painting,
  lamplit workbench, sleeping cat, drifting dust motes.
- 🎒 **Inventory & objectives** — named items along the bottom, three lock
  chips up top, elapsed timer, move counter, three escalating hints.
- 🏆 **Graded escape** — S/A/B/C grade from time, moves and hints, with a dawn
  win screen and play-again.
- ⌨ **Keyboard + mouse** — click objects, or Tab/←→ + Enter; 0–9 on the
  keypad, H hint, R restart, M mute. Every sound is synthesized WebAudio.
- 📦 **Zero dependencies, zero network** — one static `game/index.html` that
  plays fully offline in desktop Chrome.

![The workshop mid-escape: keypad safe open, inventory full, chained dial door ahead](screenshots/1-cover.jpg)

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or just open `game/index.html` in a desktop browser — it plays fully offline.
Add `?demo=1` for an autoplay that solves the room hands-free, or
`?shot=cover|title|keypad|win` to render the states used for the screenshots
in `screenshots/`.

To build the make.fun dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How to play

Search the room. The lifted rug corner, the locked drawer and the clockmaker's
note point you at the safe; the stopped clock confesses its code. What the safe
holds opens the cabinet, what the cabinet holds wakes the clock, and what the
clock hides — plus the painting's symbol order — opens the door. Ring the
ninth bell before dawn.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?ref=vmkcb50q&utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
