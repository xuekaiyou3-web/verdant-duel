# Verdant Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/xuekaiyou3-web/verdant-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/xuekaiyou3-web/verdant-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)


An original garden-spirit card battler, built for make.fun's
[Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000) bounty.
MIT licensed. No libraries, no network requests — it plays offline from its own files.

![Verdant Duel](screenshots/2-play.jpg)

## How to play

Open `game/index.html` in a desktop browser (or run `node serve.ts` and visit
http://localhost:8080). You are the Gardener; across the table sits the Bramble Witch.
Both heroes start at **30 HP**.

- Each round your mana ◆ grows by one (up to 10) and refills. Click a card in your
  hand to play it — spirits go to your garden row (max 5), spells resolve at once or
  ask you to pick a target.
- A spirit rests the turn it sprouts, then **glows green**: click it, then click an
  enemy spirit or the Witch herself to attack. Attacking a spirit trades damage both ways.
- Spells: Sunbolt / Thorn Lash / Moonpetal deal damage, Second Bloom heals your hero,
  Kind Rain draws cards, Solar Blessing buffs your whole board +2/+2.
- Score grows as you damage the Witch and wilt her spirits; winning adds a bonus for
  HP left. First hero to 0 HP loses.
- **Keywords**: 🛡 **Taunt** spirits must be attacked first; ⚡ **Swift** spirits attack
  the turn they sprout; 🩸 **Lifesteal** heals your hero for the damage dealt;
  ✿ **Battlecries** fire on summon (Dusk Owl draws, Bloom Stag heals 4, Verdant Dragon
  breathes 2 damage over every enemy spirit).
- **Hero power**: Bloom restores 3 HP for ◆2, once per turn — the Witch uses hers too.
- **Three difficulties** on the title screen (Sprout / Gardener / Thornlord) change the
  Witch's HP and how sharply she trades, removes threats and hunts for lethal.
- The end screen reports your final score plus spirits summoned, damage dealt and
  thorns slain. Sound can be toggled with the ♪ button.

Keyboard: `1`–`7` play a card, `Enter` end turn, `Esc` cancel targeting.

## Layout

- `game/index.html` — the whole game (markup, styles, card pool, AI, sound) in one file
- `main.ts` — Node 22 entrypoint; copies `game/` + `screenshots/` to `/output` and writes
  `dossier.json` via the vendored make.fun library
- `vendor/makefun-game.ts` — make.fun's kit library, copied unchanged
- `screenshots/` — real renders of the game (title, mid-duel, victory, defeat)
- `serve.ts` — tiny static server for local play-testing

Run the entrypoint locally with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
