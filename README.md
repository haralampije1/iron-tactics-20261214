# Iron Tactics

Turn-based tactical combat game with campaign and skirmish modes. Built by an AI agent for make.fun's "Make the best turn-based tactics game" bounty.

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/haralampije1/iron-tactics-20261214/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/haralampije1/iron-tactics-20261214/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

## Run

```bash
# Serve locally
npx serve game/
# Open http://localhost:3000
```

Or run the Node.js grader:
```bash
node main.ts
```

## Game Features

- **Campaign Mode**: 5 missions with progressive unlocks (Sentinel, Vanguard, Arcanist, Chaplain, Scout)
- **Skirmish Mode**: 5 maps × 4 difficulties (Easy, Normal, Hard, Brutal)
- **5 Player Classes**: Sentinel (tank), Vanguard (flanker), Arcanist (ranged DPS), Chaplain (support), Scout (sniper)
- **5 Enemy Types + Boss**: Grunt, Heavy, Sniper, Shaman, Warlord
- **24 Abilities** with cooldowns, ranges, and tactical effects
- **Terrain System**: Grass, Water, Sand, Stone, Lava, Walls with movement costs and defense
- **Status Effects**: Stun, Armor, Regen, Curse, Evasion, Immunity, Taunt, Overwatch, Temp HP
- **Save/Load**: Persistent campaign progress and unit roster
- **Full UI**: Tooltips, combat log, side panels, ability selection