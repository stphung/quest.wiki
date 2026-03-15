# Prestige

Prestige is the core progression system in Quest. When you reach a high enough level, you can reset your character in exchange for permanent bonuses that make every future run stronger and faster.

## How Prestige Works

When you prestige:

**Reset (temporary):**
- Character level goes back to 1
- All attributes reset to base value (10)
- XP resets to 0
- All equipment is cleared (unless you have a [[Haven]] Vault)
- Zone progress resets to Zone 1
- Active dungeons and fishing sessions end

**Kept (permanent):**
- Prestige rank increases by 1
- Fishing rank and fish caught progress
- [[Haven]] rooms and upgrades
- [[Soulforge]] enhancement levels
- [[Achievements]] progress
- Challenge minigame stats
- [[Stormglass]] balance and sigil slots
- [[The Deep]] state (guild rank, infrastructure, cleared layers, mercenaries, missions, Warband Marks)
- [[Loom of Worlds]] state (Extractors, Shuttles, Woven Pattern progress)

## Prestige Tiers

Each prestige rank has a name, a level requirement, and an XP multiplier. The multiplier follows a diminishing-returns formula: **1.0 + 0.5 x rank^0.7**

### Metals (Ranks 1-4)

| Rank | Name | Required Level | XP Multiplier |
|------|------|---------------|---------------|
| 1 | Bronze | 10 | 1.5x |
| 2 | Silver | 25 | 1.81x |
| 3 | Gold | 50 | 2.08x |
| 4 | Platinum | 65 | 2.32x |

### Gems (Ranks 5-9)

| Rank | Name | Required Level | XP Multiplier |
|------|------|---------------|---------------|
| 5 | Diamond | 80 | 2.54x |
| 6 | Emerald | 90 | 2.75x |
| 7 | Sapphire | 100 | 2.95x |
| 8 | Ruby | 110 | 3.14x |
| 9 | Obsidian | 120 | 3.33x |

### Cosmic (Ranks 10-14)

| Rank | Name | Required Level | XP Multiplier |
|------|------|---------------|---------------|
| 10 | Celestial | 130 | 3.51x |
| 11 | Astral | 140 | 3.68x |
| 12 | Cosmic | 150 | 3.85x |
| 13 | Stellar | 160 | 4.01x |
| 14 | Galactic | 170 | 4.17x |

### Divine (Ranks 15-19)

| Rank | Name | Required Level | XP Multiplier |
|------|------|---------------|---------------|
| 15 | Transcendent | 180 | 4.33x |
| 16 | Divine | 190 | 4.48x |
| 17 | Exalted | 200 | 4.63x |
| 18 | Mythic | 210 | 4.78x |
| 19 | Legendary | 220 | 4.93x |

### Eternal (Rank 20+)

| Rank | Name | Required Level | XP Multiplier |
|------|------|---------------|---------------|
| 20 | Eternal | 235 | 5.07x |
| 25 | Eternal | 310 | 5.76x |
| 30 | Eternal | 385 | 6.41x |
| 50 | Eternal | 685 | 8.73x |

From rank 20 onward, all ranks are named "Eternal" and the level requirement increases by 15 per rank. The XP multiplier continues to grow, but with diminishing returns -- each rank gives a smaller boost than the last.

## Attribute Cap

Each prestige rank raises your attribute cap by 5:

| Prestige Rank | Attribute Cap |
|---------------|---------------|
| 0 (none) | 20 |
| 1 (Bronze) | 25 |
| 5 (Diamond) | 45 |
| 10 (Celestial) | 70 |
| 20 (Eternal) | 120 |

Higher attribute caps mean your character's stats can grow much higher during each run, making you significantly more powerful by the time you prestige again.

## Combat Bonuses

In addition to the XP multiplier, each prestige rank gives flat combat bonuses that apply immediately in every fight:

| Bonus | Formula | P1 | P5 | P10 | P20 |
|-------|---------|-----|-----|------|------|
| Flat Damage | 5.0 x rank^0.7 | +5 | +15 | +25 | +40 |
| Flat Defense | 3.0 x rank^0.6 | +3 | +7 | +11 | +18 |
| Crit Chance | +0.5% per rank (max 15%) | +0.5% | +2.5% | +5% | +10% |
| Flat HP | 15.0 x rank^0.6 | +15 | +39 | +59 | +90 |

These bonuses are a huge deal. The flat damage bonus bypasses enemy defense scaling, meaning it stays relevant even in late-game zones. Combined with higher attribute caps and the XP multiplier, each prestige makes you substantially more powerful.

## Zone Unlocks

Higher prestige ranks unlock new zones to explore:

| Prestige Rank | New Zones Available |
|--------------|---------------------|
| 0 | Meadow, Dark Forest |
| 5 | Mountain Pass, Ancient Ruins |
| 10 | Volcanic Wastes, Frozen Tundra |
| 15 | Crystal Caverns, Sunken Kingdom |
| 20 | Floating Isles, Storm Citadel |
| 25 | The Expanse (Zone 11, also requires Zone 10 clear) |
| 50 | Zones 12-14 (also requires [[The Deep]] Layer 3) |
| 75 | Zones 15-17 (also requires Deep Layer 7) |
| 100 | Zones 18-20 (also requires Deep Layer 12) |
| 150 | Zones 21-23 (also requires Deep Layer 18) |
| 200 | Zones 24-26 (also requires Deep Layer 25) |
| 300 | Zones 27-30 (also requires Deep Layer 30) |
| 2,000 | Zones 31-34 (also requires 4 [[Loom of Worlds|Loom]] patterns) |
| 5,000 | Zones 35-38 (also requires 8 patterns + [[Ascension]] VII) |
| 15,000 | Zones 39-42 (also requires 16 patterns + Ascension VIII) |
| 30,000 | Zones 43-46 (also requires 22 patterns + Ascension IX) |
| 50,000 | Zones 47-50 (also requires 28 patterns + Ascension X) |

When you prestige, all zones up to your new prestige rank's tier are immediately available. You can travel to any unlocked zone without having to clear earlier ones.

Fracture zones (12-30) use **dual-gating** -- you need both the prestige rank *and* the corresponding Deep layer breakthrough to access them. Loom zones (31-50) use **triple-gating** -- you need the prestige rank, Woven Patterns from the [[Loom of Worlds]], and (for Z35+) the corresponding [[Ascension]] level. See [[Zones and Progression]] for the full zone breakdown.

## System Unlocks

Certain game systems are only available after reaching specific prestige ranks:

| System | Required Prestige | Description |
|--------|-------------------|-------------|
| [[Challenges]] | P1+ | Minigames start appearing randomly |
| [[Haven]] | P10+ | Account-level base building with bonuses |
| [[Soulforge]] | P15+ | Equipment enhancement system |
| [[Stormglass]] | P15+ | Currency for invoking challenges, time surges, and Storm Sigils |
| [[The Deep]] | P15+ and first Endless kill | Endgame mercenary expedition system (opened with **D**) |
| [[Ascension]] | Deep Layer 3+ | Per-character combat power multiplier (costs PR) |
| [[Loom of Worlds]] | Gateway opened (Deep Layer 30) | Resource production chain system |

### Ascension and PR Investment

The [[Ascension]] system uses prestige ranks as its currency. Each Ascension level costs a significant amount of PR (35 to 500 per level for I-VI; VII-X cost 1,500 / 4,000 / 8,000 / 15,000 PR respectively). The total for levels I-X is 29,745 PR (1,245 for I-VI, 28,500 for VII-X). Ascension levels survive prestige, so the PR investment is permanent -- but the ranks themselves are consumed and gone. Note that Ascension VII-X are gated by [[Loom of Worlds]] Woven Patterns in addition to their PR cost. See [[Ascension]] for the full cost table and strategy advice.

## Vault: Keeping Items Through Prestige

If you've built the **Vault** room in [[Haven]], you can preserve some equipment through a prestige. The number of items you keep depends on the Vault's upgrade tier:

- Tier 1: Keep 1 item
- Tier 2: Keep 3 items
- Tier 3: Keep 5 items

This is especially valuable for preserving high-rarity items from late-game zones.

## Strategy Tips

- **Prestige as soon as you can.** The XP multiplier makes your next run noticeably faster, and the combat bonuses help you push further.
- **Don't grind to extreme levels before your first few prestiges.** Early prestige levels are cheap (level 10, 25, 50) and the multiplier gains are proportionally the biggest.
- **The diminishing returns on the XP multiplier are by design.** Later prestiges take longer and give smaller percentage gains, creating a "wall" feeling. This is where [[Haven]], [[Soulforge]], and better equipment become important.
- **Remember your fishing rank is preserved.** Fishing progress carries across prestiges, so catching fish is always worthwhile.

## Related Pages

- [[Combat]] -- How prestige bonuses affect combat
- [[Zones and Progression]] -- Zone prestige requirements (including fracture zones P50-P300)
- [[Haven]] -- Account-level bonuses and the Vault
- [[Soulforge]] -- Equipment enhancement
- [[Stormglass]] -- Currency and Storm Sigils (unlocks at P15+)
- [[Ascension]] -- Combat power multiplier purchased with PR
- [[The Deep]] -- Deep layer milestones gate fracture zones and Ascension
- [[Loom of Worlds]] -- Resource production system (unlocked via Deep Gateway)
- [[Strategy Guide]] -- Prestige timing and efficiency tips
