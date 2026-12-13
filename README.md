# Ashen Banner

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/ululnuta72/ashen-banner/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/ululnuta72/ashen-banner/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Ashen Banner is a turn-based tactics campaign in three fields. Five souls — Bram the knight, Sella the archer, Odo the mage, Miren the cleric and Fenn the scout — fight across a river ford, a cinderwood and the Ashen Keep against ash-raiders who advance in speed order, pick the shot that hurts most, and hunt your cleric first. Every hero carries one signature ability on a cooldown: Shield Wall halves incoming damage, Piercing Shot ignores forest cover at range 4, Ember Nova blasts a tile and everything beside it, Mend restores 12 HP, and Shadow Dash lets the scout strike and slip away. Terrain decides fights: forest gives +20 cover, hills extend a ranged shot by one, forts mend 3 HP a turn, and the river only crosses at the ford. Move tiles, strike ranges, a damage/hit/counter forecast and the full turn-order strip are always on screen, so every loss is a decision you can read.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080. No build step, no network: one static HTML file, canvas painting and synthesised audio.

- Click a blue unit: blue tiles are its move, red rings are foes in range
- Attack / Ability buttons, or click a highlighted target; hover for the forecast
- Undo move before you commit; Wait ends a unit; End turn hands over to the raiders
- Keyboard: arrows + Enter move the cursor, Tab cycles ready units, E ends the turn, Esc cancels

## Layout

- `game/index.html` — the whole playable game (three chapters, five classes, enemy AI, abilities)
- `main.ts` — hand-in program that copies `game/` and `screenshots/` and writes `dossier.json`
- `screenshots/` — browser renders from the game's `?shot=` scenes in `shots.json`

Licensed under the MIT License.

## Screenshots

![Sella the archer selected at the ford: blue move tiles, foes in bowshot across the river](screenshots/1-battle.jpg)

![Odo's Ember Nova targeting three raiders in the cinderwood](screenshots/2-nova.jpg)

![Title screen: five souls, three fields, one banner](screenshots/3-title.jpg)

![Victory at the Ashen Keep after the warlord falls](screenshots/4-victory.jpg)
