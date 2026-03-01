# Ascension

Ascension is a per-character combat power multiplier system that dramatically boosts your damage, defense, and HP. It's the key to surviving the fracture zones (Zones 12-30), where enemy stats scale exponentially beyond what prestige bonuses alone can handle.

## How It Works

Ascension levels are purchased with **prestige ranks** and gated by **[[The Deep]] layer milestones**. Each Ascension level multiplies all your combat stats -- damage, defense, and max HP -- by a fixed factor. The multiplier is cumulative: Ascension I doubles your power, Ascension II quadruples it, and so on up to 64x at Ascension VI.

Ascension is available once you've begun pushing into [[The Deep]] and unlocking fracture zones. Each Deep layer breakthrough that opens a new fracture chapter also makes the corresponding Ascension level available.

### Key Properties

- **Per-character**: Each character has their own Ascension level
- **Survives prestige**: Your Ascension level is never reset when you prestige
- **PR is consumed**: The prestige ranks spent on Ascension are permanently deducted
- **Multiplicative**: Ascension multiplies your stats *after* all other bonuses (prestige flat bonuses, Haven, equipment, Soulforge, god items, sigils)

## Ascension Table

| Level | Deep Gate | PR Cost | Cumulative PR | Combat Multiplier |
|-------|-----------|---------|--------------|-------------------|
| I | Layer 3 | 35 PR | 35 | 2x |
| II | Layer 7 | 65 PR | 100 | 4x |
| III | Layer 12 | 120 PR | 220 | 8x |
| IV | Layer 18 | 200 PR | 420 | 16x |
| V | Layer 25 | 325 PR | 745 | 32x |
| VI | Layer 30 | 500 PR | 1,245 | 64x |

**Total cost for Ascension I through VI: 1,245 prestige ranks.**

### Beyond Level VI

Ascension levels beyond VI are available without Deep layer gates (PR cost only). The multiplier switches from doubling (2^level) to 1.5x per level:

| Level | PR Cost | Combat Multiplier |
|-------|---------|-------------------|
| VII | 575 PR | 96x |
| VIII | 650 PR | 144x |
| IX | 725 PR | 216x |
| X | 800 PR | 324x |

The cost formula for levels VII+ is: **500 + 75 x (level - 6) PR**.

## What Ascension Multiplies

The Ascension multiplier is applied to three combat stats:

- **Damage**: Your final damage output (after all other bonuses) is multiplied
- **Defense**: Your defense value is multiplied
- **Max HP**: Your maximum HP is multiplied

This means Ascension makes you both hit harder and survive longer. At Ascension VI (64x), a character with 100 base HP effectively has 6,400 HP, and a character dealing 50 damage effectively deals 3,200.

## How to Ascend

1. Open the stats panel and look for the Ascension option (shown when eligible)
2. You need both enough prestige ranks **and** the required Deep layer cleared
3. Confirm the Ascension to spend the PR and gain the multiplier

If you don't meet the requirements, the game tells you exactly what's needed (e.g., "Requires Deep Layer 7" or "Requires 65 PR").

## Ascension and Fracture Zones

Ascension is tightly linked to the fracture zone progression system. Each chapter's unlock follows this pattern:

1. Push deeper in [[The Deep]] to clear the required layer
2. A Deep layer breakthrough unlocks the corresponding fracture chapter *and* Ascension level
3. Spend PR on the new Ascension level to gain the combat multiplier
4. Use the multiplied stats to progress through the newly unlocked fracture zones

Without Ascension, fracture zone enemies are effectively impossible -- their stats scale at 1.6x per zone from Zone 11's base, quickly outstripping what prestige bonuses alone can provide.

## Achievements

Ascension milestones unlock achievements in the Prestige category:

| Achievement | Requirement | Points | Title |
|------------|-------------|--------|-------|
| Ascension I | Reach Ascension I | 25 | Ascended I |
| Ascension II | Reach Ascension II | 50 | -- |
| Ascension III | Reach Ascension III | 50 | Ascended III |
| Ascension IV | Reach Ascension IV | 100 | -- |
| Ascension V | Reach Ascension V | 100 | -- |
| Ascension VI | Reach Ascension VI | 250 | Ascended VI |

## Strategy Tips

- **Don't rush Ascension I.** You need Deep Layer 3 and 35 PR. Focus on building your Deep infrastructure and merc roster first -- the layer breakthroughs will come naturally.
- **Ascend before pushing fracture zones.** Each Ascension level is specifically designed to match the combat power needed for its corresponding chapter. Without Ascension III, for example, The Black Mouth (Zones 18-20) will be extremely punishing.
- **Budget your PR carefully.** Ascension I-VI costs a total of 1,245 PR. That's PR not going into Haven, Soulforge, or raw combat bonuses. Plan your investments.
- **Ascension VI is the big milestone.** At 64x multiplier, it's a massive power spike. Levels VII+ use diminishing 1.5x returns and have no Deep gate, making them purely a PR sink for incremental gains.
- **Ascension survives prestige.** Once you've purchased an Ascension level, it's permanent on that character. The PR is spent, but the multiplier stays forever.

## Related Pages

- [[Prestige]] -- Prestige ranks used to purchase Ascension levels
- [[The Deep]] -- Deep layer milestones that gate Ascension
- [[Zones and Progression]] -- Fracture zones that require Ascension to progress
- [[Strategy Guide]] -- Overall progression advice including Ascension timing
- [[Achievements]] -- Ascension milestone achievements
