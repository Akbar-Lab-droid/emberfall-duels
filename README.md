# emberfall-duels

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Akbar-Lab-droid/emberfall-duels/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Akbar-Lab-droid/emberfall-duels/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Emberfall Duels** is an original card game for the desktop browser — a
campaign of **five wardens** across a five-lane table, built around the
**☄ Falling Ember**: every round an ember is forecast for one lane, and when
it lands, Ember allies there grow stronger while everyone else burns.
Position your allies around the forecast, trigger **house resonance**
(two allies of one house gain +1 attack), and after each victory **draft a
card** into your deck and claim a **relic** before the next warden.
Progress, relics, drafted cards and lifetime stats persist in
`localStorage`. All offline from a single static file — no network, no
libraries, original inline-SVG card art.

## What's in the game

- **Campaign ladder** — Sella of Cinders, Ondine the Brinecaller,
  Thistlemother Yara, Astrologer Vey, and Morvain the Ash Warden, each with
  a distinct house-biased deck, life total and hero power (Cinderlash,
  Tidecall, Rootgift, Star Reading, Ashen Decree).
- **40 distinct cards** across four houses (Ember, Tide, Thorn, Star) —
  allies and targeted spells, with rarity gems and five keywords:
  **Guard** (must be fought first), **Swift** (attacks at once), **Drain**
  (heals your hero), **Ward** (blocks the first damage) and **Frenzy**
  (attacks twice).
- **The Falling Ember** — a forecast lane is highlighted on the table and
  in the sidebar; at the start of your next turn it lands: Ember allies in
  that lane gain +1 attack permanently, other allies there take 1 damage.
- **Draft & relics** — after every win, pick 1 of 3 rare-or-better cards
  for your deck and 1 of 3 passive relics (Emberheart, Tideglass, Star
  Compass, Thornmantle, Phoenix Feather, Ashen Crown).
- **Full presentation** — title screen with campaign map and stats, clean
  five-lane table with labeled lanes, readable cost/attack/health badges,
  live duel score and chronicle, attack lunges, floating damage numbers,
  drifting embers, synthesized sound with mute, victory and defeat screens.
- **Keyboard + mouse** — click cards, lanes and targets, or play entirely
  by keys. Seeded RNG (`?seed=`) and screenshot scenes (`?shot=title|play|draft|win|lose`).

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

- Click a glowing card in your hand. Allies ask you to choose a lane;
  aimed spells ask you to click a target (any ally or hero).
- Click a ready ally (green glow), then the warden or one of their allies,
  to attack. Guard allies must be fought first.
- Watch the Falling Ember forecast and the resonance panel — lane
  placement and house pairs win duels.
- Keys: `1`–`8` select a card, `←`/`→` choose lane, `A` cycle attackers,
  `Enter` confirm, `E` end turn, `Esc` cancel, `M` mute.
- Win a duel by reducing the warden to 0 life; lose if yours reaches 0.
  Beat all five wardens to become Champion of the Four Houses.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rnr3qypn&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
