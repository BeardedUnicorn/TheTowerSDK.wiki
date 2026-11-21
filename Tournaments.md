> _Generated from the data in the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main), game version v29.2.0. Edits made here are overwritten on the next push._

# Tournaments

- Tournaments are competitive events with 30 players per bracket.
- Tournament leagues include Copper, Silver, Gold, Platinum, Champion, Legend, and Mythic (v29).
- Primary rewards are gems and power stones; Legend and Mythic additionally reward keys used in the Vault tech trees.
- Tournaments are the main recurring source of power stones for Ultimate Weapon progression.

## Entering

- Tournaments unlock at Milestones Tier 1 Wave 60.
- Entering a tournament run costs one tournament ticket.
- The highest wave reached in that run is the score used for tournament ranking and rewards.
- Tournaments cannot be joined while the account is already inside another active run.
- One free ticket is granted whenever a tournament starts.
- Extra tickets can be earned by watching an ad or by spending gems.
- Gem ticket price starts at 10 gems and increases by 10 gems for each additional ticket purchased during the same tournament window.

| Starts on | Time (UTC) |
| --- | --- |
| Wednesday | 00:00 |
| Saturday | 00:00 |

## Leagues

| League | Players | Rewards |
| --- | --- | --- |
| Copper | 30 | Gems, Power Stones |
| Silver | 30 | Gems, Power Stones |
| Gold | 30 | Gems, Power Stones |
| Platinum | 30 | Gems, Power Stones |
| Champion | 30 | Gems, Power Stones |
| Legend | 30 | Gems, Power Stones, Keys |
| Mythic | 30 | Gems, Power Stones, Keys |

## Promotion And Demotion

- As of v25, the top four players in each league are promoted to the next league. Mythic has no higher league.
- From Platinum onward (including Legend and Mythic), ranks 25–30 are demoted to the league below.
- Copper and Silver are protected leagues in the sense that once they are left, the account cannot be demoted back into them.
- Mythic is the top league; Legend promotes into Mythic.

| League | Promoted up to rank | Promotes To | Demoted from rank | Demotes To |
| --- | --- | --- | --- | --- |
| Copper | 4 | Silver | — | — |
| Silver | 4 | Gold | — | — |
| Gold | 4 | Platinum | — | — |
| Platinum | 4 | Champion | 25 | Gold |
| Champion | 4 | Legend | 25 | Platinum |
| Legend | 4 | Mythic | 25 | Champion |
| Mythic | 4 | — | 25 | Legend |

## Difficulty And Heat

- Tournament leagues use tier-plus difficulty, which scales enemy stats more aggressively than the normal tier ladder.
- League tier+ bases: Copper T1+, Silver T3+, Gold T5+, Platinum T8+, Champion T12+, Legend T17+, Mythic T23+.
- Copper is harder than Tier 1 but easier than Tier 2, while Champion sits between Tier 11 and Tier 12 in raw stat scaling.
- Enemy stat growth increases across leagues for health, attack, mass, and effective movement pressure.
- Heat ramps up over the run and reaches maximum strength at wave 1000 for most modifiers, while More Bosses stays fixed by league.
- Heat is active in every league above Copper and adds static plus random battle-condition pressure to tournament runs.
- More Bosses is always present and shortens the boss cycle by league, from every 10 waves in Copper to every 4 waves in Mythic (v29 TournamentHeatDataByLeague CreateConstantLevels for index 11; interval = 10 − stored level).
- Gold, Platinum, Champion, Legend, and Mythic do **not** guarantee ELS subtract heat in v29: TournamentHeatDataByLeague has no conditionIndex 22 for any league, FixedHeat returns empty when isTournament, and heatLevel[22] stays 0 (prior SDK 10/20/30/50 were misreads of other CreateConstantLevels).
- Skip Reduction - Multiply (index 28) remains a separate tournament BC; do not confuse its levels with ELS subtract.
- From Platinum upward (including Mythic), either Death Defy Down or Energy Shields Down is also active alongside the league-specific random conditions.

| League | Has Heat | More Bosses Every Waves | Random Battle Condition Count | Guaranteed Heat Rules |
| --- | --- | --- | --- | --- |
| Copper | No | 10 | 0 | — |
| Silver | Yes | 9 | 1 | — |
| Gold | Yes | 8 | 2 | — |
| Platinum | Yes | 7 | 3 | Death Defy Down or Energy Shields Down |
| Champion | Yes | 6 | 4 | Death Defy Down or Energy Shields Down |
| Legend | Yes | 5 | 5 | Death Defy Down or Energy Shields Down |
| Mythic | Yes | 4 | 6 | Death Defy Down or Energy Shields Down |

## Rewards

If players tie, every tied player receives the rewards of the lowest rank held within that tied group.

### Copper

| Rank | Gems | Stones | Keys |
| --- | --- | --- | --- |
| 1 | 100 | 20 | 0 |
| 2 | 80 | 18 | 0 |
| 3 - 4 | 65 | 16 | 0 |
| 5 - 6 | 50 | 12 | 0 |
| 7 - 8 | 45 | 10 | 0 |
| 9 - 10 | 40 | 9 | 0 |
| 11 - 12 | 30 | 8 | 0 |
| 13 - 15 | 20 | 7 | 0 |
| 16 - 22 | 15 | 6 | 0 |
| 23 - 30 | 10 | 5 | 0 |

### Silver

| Rank | Gems | Stones | Keys |
| --- | --- | --- | --- |
| 1 | 200 | 40 | 0 |
| 2 | 150 | 35 | 0 |
| 3 - 4 | 100 | 30 | 0 |
| 5 - 6 | 75 | 20 | 0 |
| 7 - 8 | 65 | 19 | 0 |
| 9 - 10 | 60 | 18 | 0 |
| 11 - 12 | 55 | 17 | 0 |
| 13 - 15 | 50 | 16 | 0 |
| 16 - 22 | 45 | 14 | 0 |
| 23 - 30 | 40 | 12 | 0 |

### Gold

| Rank | Gems | Stones | Keys |
| --- | --- | --- | --- |
| 1 | 300 | 80 | 0 |
| 2 | 250 | 70 | 0 |
| 3 - 4 | 200 | 60 | 0 |
| 5 - 6 | 150 | 40 | 0 |
| 7 - 8 | 125 | 30 | 0 |
| 9 - 10 | 100 | 28 | 0 |
| 11 - 12 | 90 | 26 | 0 |
| 13 - 15 | 80 | 24 | 0 |
| 16 - 22 | 70 | 22 | 0 |
| 23 - 30 | 50 | 20 | 0 |

### Platinum

| Rank | Gems | Stones | Keys |
| --- | --- | --- | --- |
| 1 | 425 | 180 | 0 |
| 2 | 400 | 160 | 0 |
| 3 - 4 | 375 | 140 | 0 |
| 5 - 6 | 275 | 80 | 0 |
| 7 - 8 | 260 | 70 | 0 |
| 9 - 10 | 245 | 60 | 0 |
| 11 - 12 | 230 | 56 | 0 |
| 13 - 15 | 215 | 53 | 0 |
| 16 - 24 | 200 | 50 | 0 |
| 25 - 30 | 100 | 20 | 0 |

### Champion

| Rank | Gems | Stones | Keys |
| --- | --- | --- | --- |
| 1 | 550 | 300 | 0 |
| 2 | 525 | 280 | 0 |
| 3 - 4 | 500 | 260 | 0 |
| 5 - 6 | 375 | 180 | 0 |
| 7 - 8 | 360 | 170 | 0 |
| 9 - 10 | 345 | 160 | 0 |
| 11 - 12 | 330 | 150 | 0 |
| 13 - 15 | 315 | 125 | 0 |
| 16 - 24 | 300 | 100 | 0 |
| 25 - 30 | 175 | 20 | 0 |

### Legend

| Rank | Gems | Stones | Keys |
| --- | --- | --- | --- |
| 1 | 675 | 375 | 25 |
| 2 | 650 | 350 | 20 |
| 3 - 4 | 625 | 325 | 15 |
| 5 - 6 | 475 | 275 | 10 |
| 7 - 8 | 460 | 260 | 8 |
| 9 - 10 | 445 | 245 | 6 |
| 11 - 12 | 430 | 230 | 4 |
| 13 - 15 | 415 | 215 | 2 |
| 16 - 24 | 400 | 200 | 1 |
| 25 - 30 | 250 | 100 | 0 |

### Mythic

| Rank | Gems | Stones | Keys |
| --- | --- | --- | --- |
| 1 | 900 | 475 | 50 |
| 2 | 800 | 450 | 45 |
| 3 - 4 | 700 | 425 | 40 |
| 5 - 6 | 650 | 400 | 37 |
| 7 - 8 | 600 | 385 | 34 |
| 9 - 10 | 575 | 370 | 31 |
| 11 - 12 | 550 | 355 | 28 |
| 13 - 15 | 525 | 340 | 25 |
| 16 - 24 | 500 | 325 | 20 |
| 25 - 30 | 335 | 225 | 8 |

---

_Read from `TOURNAMENT_LEAGUES`, `TOURNAMENT_REWARD_TABLES`, `TOURNAMENT_HEAT_PROFILES`, `TOURNAMENT_PROMOTION_RULES` in `@beardedunicorn/thetowersdk/data`. Game data as of v29.2.0._
