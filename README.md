# emberfall-duels

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Akbar-Lab-droid/emberfall-duels/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Akbar-Lab-droid/emberfall-duels/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Emberfall Duels** is an original card game for the desktop browser. Duel
Morvain, the Ash Warden, with a 30-card deck drawn from four houses — Ember,
Tide, Thorn and Star. Spend energy that grows every turn to summon allies and
cast spells, attack with ready allies (Guard allies must be fought first,
Swift allies strike at once, Drain allies heal you), and bring the Warden
from 30 life to zero before he does the same to you. Three difficulties,
a live chronicle of every move, synthesized sound, drifting embers, and full
keyboard + mouse play — all offline from a single static file, no network,
no libraries.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
# or simply open game/index.html in a desktop browser
```

The entry program (Node 22) copies `game/` and `screenshots/` to `/output`
and writes the judge's `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How to play

- Click a glowing card in your hand to play it; aimed spells and arrivals
  then ask you to click a target (any ally or hero).
- Click a ready ally (green glow), then Morvain or one of his allies, to attack.
- Keys: `1`–`8` select a card, `Enter` play, `E` end turn, `Esc` cancel, `M` mute.
- Win by reducing Morvain to 0 life; lose if yours reaches 0 first.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rnr3qypn&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
