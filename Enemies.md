> _Generated from the data in the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main), game version v29.2.0. Edits made here are overwritten on the next push._

# Enemies

- Enemy categories are Normal, Elite, Fleet, and Boss.
- Spawn caps at one time: normal enemies 120, each elite type 8 plus up to 20 Scatter splits, bosses 10, each fleet type 10 plus 30 escorts. Fleets and their escorts do not use normal slots.
- Shared mechanics include a 4% damage heat-up per hit, 50% coin decay after more than 3 waves alive, and 4% mass growth for each wave an enemy survives.

## Enemy Types

| Enemy | Summary |
| --- | --- |
| Basic | baseline enemy with no special behavior |
| Fast | 2.1x basic speed (faster from wave 750) and worth 2 base coins |
| Tank | 0.6x basic speed, 5x basic health, worth 4 base coins |
| Ranged | ranged attacker worth 2 base coins |
| Protector | aura blocks insta-kills and reduces nearby damage taken |
| Boss | 0.4x speed and 20x health versus basic baseline, appears on boss waves |
| Vampire | 2x basic health, drains 2% tower max health per second, suppresses regen effects |
| Ray | basic health, charges 30 seconds then fires for 2x basic enemy damage, immune to knockback |
| Scatter | 2x basic health and repeatedly splits with halved health |
| Saboteur | 20x basic health; lowers an ultimate weapon main-stat level per attack until killed |
| Commander | 20x basic health; pulses +15% enemy health, mass and speed, with eight boosts maximum for mass/speed |
| Overcharge | 20x basic health; starts with tier wave-one damage and gains 1.4x damage per successful hit, plus an in-range parting shot |

## Normal Enemies And Bosses

- Normal enemies include Basic, Fast, Ranged, Tank, and Protector, and their spawn percentages sum to 100% each wave.
- Protectors have special spawn limits and cooldown behavior with a limited concurrent count.
- Bosses spawn at 100% on boss waves, usually every 10 waves unless battle conditions change that cadence.
- Bosses are immune to orbs except boss orb hit lab effects, death ray, shockwave, and Black Hole, and they can drop Common and Rare modules and reroll shards.

### Boss Waves

| Tier | Every Waves |
| --- | --- |
| 14 | 9 |
| 15 | 8 |
| 16 | 7 |
| 17 | 6 |
| 18 | 5 |
| 19 | 5 |
| 20 | 5 |
| 21 | 5 |
| 22 | 5 |
| 23 | 5 |
| 24 | 5 |

## Elite Enemies

- Elite enemies are Vampire, Ray, and Scatter.
- Elite spawn is limited to one per wave early and up to two at higher waves. The UI can show 33% when one elite is guaranteed plus a possible second, and 100% when two are guaranteed.
- Elites are immune to orbs, death ray, shockwave, and Black Hole.
- Elite enemies drop elite cells on defeat, and Scatter children do not count toward the elite on-screen cap.

### Elite Cells By Tier

- Elite Cells only come from defeating Vampire, Ray, and Scatter elites.
- For Tiers 1 through 13, each elite drops between 1 and X cells where X equals the current tier, for an average of (1 + X) / 2.

| Tier | Minimum Cells | Maximum Cells | Average Cells | Average Increase From Prior Percent |
| --- | --- | --- | --- | --- |
| 14 | 7 | 14 | 10.5 | 50 |
| 15 | 11 | 15 | 13 | 23.8 |
| 16 | 12 | 16 | 14 | 7.69 |
| 17 | 12 | 17 | 14.5 | 3.57 |
| 18 | 12 | 18 | 15 | 3.45 |
| 19 | 15 | 19 | 17 | 13.3 |
| 20 | 15 | 20 | 17.5 | 2.94 |
| 21 | 15 | 21 | 18 | 2.86 |
| 22 | 15 | 22 | 18.5 | 2.78 |
| 23 | 15 | 23 | 19 | 2.7 |
| 24 | 15 | 24 | 19.5 | 2.63 |

## Fleet Enemies

- Fleet enemies appear naturally at Tier 14 and above and at very high waves on lower tiers.
- Fleet enemies are immune to orbs, death ray, shockwave, knockback, Black Hole damage, and Black Hole pull.
- They have 85% thorns resistance, 50% resistance to several stun and slow effects, and can be targeted by tower attacks (v28.3+).
- On lower tiers they begin at wave 15000 on Tier 1 and arrive 250 waves earlier for each higher tier, then repeat every 100 waves after their first appearance.
- Saboteur has 2x speed and 20x health; each attack lowers one ultimate weapon main-stat level, restored when the Saboteur dies. The wall can block the debuff.
- Commander has 0.2x basic enemy speed and 20x health; each pulse increases nearby enemy health, mass and speed by 15%, with mass and speed capped at eight boosts.
- Overcharge has 0.2x basic enemy speed and 20x health; its damage starts at tier wave-one damage and grows by 1.4x per successful hit. It fires a parting shot on death after entering tower range.

### Fleet Spawns

| Tier | First Wave | Repeat Every Waves | Fleets Per Spawn |
| --- | --- | --- | --- |
| 14 | 2,495 | 1,000 | 1 |
| 15 | 1,495 | 750 | 1 |
| 16 | 995 | 500 | 1 |
| 17 | 495 | 250 | 1 |
| 18 | 95 | 100 | 1 |
| 19 | 45 | 50 | 1 |
| 20 | 5 | 10 | 1 |
| 21 | 5 | 10 | 2 |
| 22 | 5 | 10 | 3 |
| 23 | 5 | 10 | 3 |
| 24 | 5 | 10 | 3 |

### Fleet Rewards

| Tier | Reroll Shards |
| --- | --- |
| 1 | 1,080 |
| 2 | 1,080 |
| 3 | 1,080 |
| 4 | 1,080 |
| 5 | 1,080 |
| 6 | 1,080 |
| 7 | 1,080 |
| 8 | 1,080 |
| 9 | 1,080 |
| 10 | 1,080 |
| 11 | 1,080 |
| 12 | 1,080 |
| 13 | 1,080 |
| 14 | 1,080 |
| 15 | 1,200 |
| 16 | 1,350 |
| 17 | 1,500 |
| 18 | 1,650 |
| 19 | 1,800 |
| 20 | 1,950 |
| 21 | 2,100 |
| 22 | 2,300 |
| 23 | 2,500 |
| 24 | 2,750 |

## Enemy Labs

- Common, Fast, Tank, Ranged, Boss, and Protector enemy labs can alter the baseline assumptions behind simple x-multiplier comparisons.
- Elite-related labs include Vampire attack and health reductions, Ray attack and health reductions, Scatter attack and health reductions, Garlic Thorns, and Lightning Amplifier interactions with Scatter.

---

_Read from `ENEMY_TYPE_SUMMARIES`, `FLEET_SPAWN_ROWS`, `FLEET_REWARD_ROWS`, `ELITE_CELL_TIER_ROWS` in `@beardedunicorn/thetowersdk/data`. Game data as of v29.2.0._
