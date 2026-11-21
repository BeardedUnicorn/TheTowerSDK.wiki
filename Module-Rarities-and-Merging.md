> _Generated from the data in the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main), game version v29.2.0. Edits made here are overwritten on the next push._

# Module Rarities and Merging

## Level Cap By Rarity

| Rarity | Level cap |
| --- | --- |
| Common | 20 |
| Rare | 30 |
| Rare + | 40 |
| Epic | 60 |
| Epic + | 80 |
| Legendary | 100 |
| Legendary + | 120 |
| Mythic | 140 |
| Mythic + | 160 |
| Ancestral | 200 |
| Ancestral 1 | 220 |
| Ancestral 2 | 240 |
| Ancestral 3 | 260 |
| Ancestral 4 | 280 |
| Ancestral 5 | 300 |

## How Far A Module Can Be Merged

| Drawn at | Can reach |
| --- | --- |
| Common | Common |
| Rare | Legendary + |
| Epic | Ancestral 5 |

## Merge Recipes

| Base Rarity | Base Plus | Fodder Count | Fodder Rarity | Fodder Plus | Match Mode | Unique Only | Result Rarity | Result Plus | Adds Star |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rare | No | 2 | Rare | No | template | No | Rare | Yes | No |
| Rare | Yes | 2 | Rare | Yes | type | No | Epic | No | No |
| Epic | No | 1 | Epic | No | template | No | Epic | Yes | No |
| Epic | Yes | 2 | Epic | Yes | type | No | Legendary | No | No |
| Legendary | No | 1 | Epic | Yes | template | No | Legendary | Yes | No |
| Legendary | Yes | 1 | Legendary | Yes | type | Yes | Mythic | No | No |
| Mythic | No | 1 | Legendary | Yes | type | Yes | Mythic | Yes | No |
| Mythic | Yes | 2 | Epic | Yes | template | Yes | Ancestral | No | No |
| Ancestral | No | 1 | Epic | Yes | template | Yes | Ancestral | No | Yes |

|  |  |
| --- | --- |
| **Maximum copies of one module** | 18 |
| **Maximum Ancestral stars** | 5 |
| **Inventory cap** | 350 |
| **Highest module level** | 300 |

Back to [Modules](Modules).

---

_Read from `MODULE_RARITY_LEVEL_CAPS`, `MODULE_MERGE_CEILING_BY_DRAWN_RARITY`, `MODULE_MERGE_RECIPES` in `@beardedunicorn/thetowersdk/data`. Game data as of v29.2.0._
