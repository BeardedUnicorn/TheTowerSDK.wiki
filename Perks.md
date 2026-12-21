> _Generated from the data in the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main), game version v30.0.0. Edits made here are overwritten on the next push._

# Perks

- Perks are run-based advantages earned during a round.
- Perks are unlocked through labs after the Unlock Perks milestone unlock at Tier 2 Wave 150.
- Perks start appearing at wave 200 once the unlock path is complete.

## Choosing Perks

- Base perk choice count is 2 and can be increased to a maximum of 4 through Perk Option Quantity.
- First Perk Choice guarantees the selected first perk as the top option on the first offering.
- Auto Pick Perks chooses the highest-ranked perk offered, and the top choice shown when none of them is ranked.
- Auto Pick Ranking overrides First Perk Choice if a higher-ranked perk is available in that first offering.
- It is possible for all available choices to be trade-off perks even when other perk types remain in the pool.

| Pool | Chance Percent |
| --- | --- |
| standard | 68 |
| ultimate_weapon | 20 |
| trade_off | 12 |

## Standard Perks

| Perk | Times it can be taken |
| --- | --- |
| x1.20 Max Health | 5 |
| x1.15 Damage | 5 |
| x1.15 All Coin Bonuses | 5 |
| x1.15 Defense Absolute | 5 |
| x1.15 Cash Bonus | 5 |
| x1.75 Health Regen | 5 |
| Interest x1.50 | 5 |
| Land Mine Damage x3.50 | 5 |
| Free Upgrade Chance for All +5.0% | 5 |
| Defense Percent +4.00% | 5 |
| Bounce Shot +2 | 3 |
| Perk Wave Requirement -20.00% | 3 |
| Orbs +1 | 2 |
| Unlock a Random Ultimate Weapon | 1 |
| Increase Max Game Speed by +1.00 | 1 |

- Additive perks such as Defense Percent and Perk Wave Requirement use Base Value × Quantity × (1 + Standard Perk Bonus).
- Multiplicative perks such as Coin Bonus, Health, and Damage use (1 + Base Value × Quantity) × (1 + Standard Perk Bonus).
- Bounce Shot +2 is unavailable if Bounce Shot has not been unlocked.
- Standard perk bonus is increased by the Standard Perk Bonus lab.
- Since v29.2 the Defense % perk is no longer offered once Defense % reaches 98%, its cap.
- When Standard Perk Bonus is maxed, Increase Max Game Speed by +1.00 becomes +1.25, making the displayed cap 6.3 while the actual cap is 6.25.

## Ultimate Weapon Perks

| Perk | Times it can be taken |
| --- | --- |
| 4 More Smart Missiles | 1 |
| Swamp Radius x1.5 | 1 |
| +1 Wave on Death Wave | 1 |
| Extra Set of Inner Mines | 1 |
| Golden Tower Bonus x1.5 | 1 |
| Chain Lightning Damage x2 | 1 |
| Chrono Field Duration +5s | 1 |
| Black Hole Duration +12.0s | 1 |
| Spotlight Damage Bonus x1.5 | 1 |
| The Dome Cooldown -20% | 1 |

- Ultimate Weapon perks only appear when the affected weapon is unlocked.
- If the player unlocks a weapon through the random ultimate weapon perk, that weapon-specific perk can then appear during the same run.
- Golden Tower Bonus x1.5 does not apply to the Golden Tower bonus submodule effect.
- The random ultimate weapon perk picks a weapon the player does not already own and grants a semi-upgraded version for that run.
- Unlocking a weapon this way does not unlock the related labs for that run.
- Relevant module substats still affect the granted weapon during the run.
- When all ultimate weapons are already owned, the random ultimate weapon perk is removed from the pool.

| Weapon | Stone Value | Effect1 | Amount1 | Effect2 | Amount2 | Effect3 | Amount3 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Chain Lightning | 700 | Damage | x46 | Quantity | 3 | Chance | 15.5% |
| Smart Missiles | 741 | Damage | x42 | Quantity | 11 | Cooldown | 130s |
| Death Wave | 1,009 | Damage | x46 | Quantity | 2 | Cooldown | 210s |
| Chrono Field | 1,824 | Duration | 22s | Speed Reduction | 40% | Cooldown | 120s |
| Inner Land Mines | 600 | Damage | x16 | Quantity | 5 | Cooldown | 130s |
| Golden Tower | 1,639 | Bonus | x9.0 | Duration | 30s | Cooldown | 230s |
| Poison Swamp | 715 | Damage | x43 | Duration | 50s | Cooldown | 90s |
| Black Hole | 984 | Size | 50m | Duration | 20s | Cooldown | 130s |
| Spotlight | 2,426 | Bonus | x27.6 | Angle | 45 | Quantity | 1 |

## Trade-Off Perks

| Perk | Times it can be taken |
| --- | --- |
| x1.50 Tower Damage, but Bosses Have 8x Health | 1 |
| x1.80 Coins, but Tower Max Health -70% | 1 |
| Enemies Have -50% Health, but Tower Health Regen and Lifesteal -90% | 1 |
| Enemies Damage -50%, but Tower Damage -50% | 1 |
| Ranged Enemies Attack Distance Reduced, but Tower Ranged Enemies Damage x3 | 1 |
| Enemies Speed -40%, but Enemies Damage x2.5 | 1 |
| x12.00 Cash Per Wave, but Enemy Kills Don't Give Cash | 1 |
| Tower Health Regen x8.00, but Tower Max Health -60% | 1 |
| Boss Health -70%, but Boss Speed +50% | 1 |
| Lifesteal x2.50, but Knockback Force -70% | 1 |

- Improve Trade-Off Perks increases the benefit side of trade-off perks.
- The ranged-enemy-distance trade-off perk is the exception and does not scale with Improve Trade-Off Perks.

## Perk Wave Requirement

`Waves Required = (Base Waves Required - Waves Required Lab) × (1 - (Perk Wave Requirement Perk × (1 + Standard Perk Bonus / 100)))`

- Use the formula to find the first perk timing for each base-wave bracket.
- If the result includes a decimal, round it down before multiplying by perk count.
- Example: SPB 8% and 3 Perk Wave Requirement perks gives 64.8%, so (200 - 3) × (1 - 0.648) = 69.344, which floors to 69 waves.

| Minimum Perks Selected | Base Waves Required |
| --- | --- |
| 0 | 200 |
| 20 | 250 |
| 30 | 300 |
| 40 | 350 |

## Perk Labs

| Lab | Levels | Unlocks at | What it does |
| --- | --- | --- | --- |
| Unlock Perks | 1 | Milestones Tier 2 Wave 150 | Unlocks perk access and enables the other perk labs after completion. |
| Waves Required | 100 | After Unlock Perks is completed | Reduces the base waves required between perk offers. |
| Standard Perk Bonus | 25 | After Unlock Perks is completed | Scales standard perks using separate additive and multiplicative formulas. |
| First Perk Choice | 1 | Milestones Tier 2 Wave 250 and Unlock Perks completed | Guarantees the selected first perk as the top option on the first offering of the run. |
| Improve Trade-Off Perks | 10 | Milestones Tier 2 Wave 400 and Unlock Perks completed | Improves the benefit side of trade-off perks except the ranged-enemy-distance trade-off. |
| Auto Pick Perks | 1 | Milestones Tier 4 Wave 50 and Unlock Perks completed | Automatically picks the first perk listed when a perk offer appears. |
| Perk Option Quantity | 2 | Milestones Tier 4 Wave 80 and Unlock Perks completed | Raises the number of perk choices from 2 up to 4. |
| Ban Perks | 8 | Milestones Tier 5 Wave 40 and Unlock Perks completed | Allows perks to be banned from appearing during a run. |
| Auto Pick Ranking | 32 | Milestones Tier 6 Wave 10 and Auto Pick Perks completed | Lets players rank which perks auto-pick should prioritize, and it overrides First Perk Choice when both are present. |

---

_Read from `ALL_PERKS`, `PERK_POOL_RATES`, `PERK_LABS`, `PERK_WAVE_REQUIREMENT_FORMULA` in `@beardedunicorn/thetowersdk/data`. Game data as of v30.0.0._
