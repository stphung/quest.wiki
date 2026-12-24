# Equipment

Your character can equip items across 7 slots. Equipment drops from enemies and fish catches, and the game automatically equips upgrades for you.

## Equipment Slots

| Slot | What It Does |
|------|-------------|
| Weapon | Primary source of STR/INT bonuses and damage affixes |
| Armor | Main source of CON bonuses and defensive affixes |
| Helmet | Mixed stats |
| Gloves | Mixed stats, often has attack speed affixes |
| Boots | Mixed stats |
| Amulet | Often has WIS/CHA bonuses and XP/prestige affixes |
| Ring | Often has crit and damage affixes |

All slots can roll any combination of attributes and affixes. The descriptions above reflect common tendencies, not hard rules.

## Item Rarity

Items come in 6 rarity tiers, each with stronger attribute values and more affixes than the last:

| Rarity | Base Attr Value (ilvl 10) | Affixes | Notes |
|--------|---------------------------|---------|-------|
| Common | 1 | 0 | Basic stat stick |
| Magic | 1-2 | 1 | One special property |
| Rare | 2-3 | 2-3 | Solid all-around |
| Epic | 3-4 | 3-4 | Multiple strong bonuses |
| Legendary | 4-6 | 4-5 | Best possible gear |
| God | Fixed | Fixed | Unique endgame items with passives |

**Note:** Every item rolls **1-3 attributes regardless of rarity** -- rarity does not change *how many* attributes you get. What scales with rarity is the **base value** of each attribute (shown above, measured at ilvl 10 and then multiplied by the item's ilvl and quality tier) plus the number of affixes. So a Legendary isn't stronger because it has more stats -- it's stronger because each of its stats (and affixes) hits much harder.

## Item Tier (Quality)

Every item also rolls an independent **quality tier** from T0 to T9. Tier determines how strong the item's stats are within its rarity and ilvl:

| Tier | Drop Rate | Stat Multiplier | Feel |
|------|-----------|----------------|------|
| T0 | 38.0% | 0.40x | Weak |
| T1 | 24.0% | 0.47x | Below average |
| T2 | 15.0% | 0.54x | Average |
| T3 | 10.0% | 0.61x | Above average |
| T4 | 6.0% | 0.68x | Good |
| T5 | 3.5% | 0.74x | Great |
| T6 | 2.0% | 0.80x | Excellent |
| T7 | 1.0% | 0.86x | Outstanding |
| T8 | 0.4% | 0.93x | Near-perfect |
| T9 | 0.1% | 1.00x | Perfect |

Most items (62%) will be T0 or T1 with weak stats. T9 items are extremely rare (1 in 1,000) and represent the maximum possible power for their rarity and zone. A T9 Epic can dramatically outperform a T0 Legendary!

Tier is visible in the equipment panel and loot ticker, displayed with a cool-to-hot color gradient (gray for T0, gold for T9). God items always have T9.

## God Items

Three legendary items from Norse mythology sit above Legendary as the ultimate endgame gear. Each has fixed attributes, a unique combat passive, and a +40% XP bonus.

| Item | Slot | Attributes | Passive | Special |
|------|------|-----------|---------|---------|
| **Asprika** | Armor | +40 CON, +20 WIS | **Divine Bulwark**: 30% damage reduction | Massive tankiness |
| **Sleipnir** | Boots | +40 DEX, +20 WIS | **Windborne**: 100% attack speed | Also reduces regen delay, dungeon travel, and fishing timers by 50% |
| **Megingjord** | Ring | +40 STR, +20 CON | **Giant's Might**: 150% damage bonus | Raw damage powerhouse |

God items score higher than every possible drop and are never auto-replaced by regular items. The discovery and forging system for God items is coming in a future update.

## Attribute Bonuses

Each item provides flat bonuses to one or more of the six attributes:

| Attribute | Combat Effect |
|-----------|--------------|
| STR | +2 physical damage per modifier point |
| DEX | +1 defense and +1% crit chance per modifier point |
| CON | +10 max HP per modifier point |
| INT | +2 magic damage per modifier point |
| WIS | +5% XP gain per modifier point |
| CHA | +10% prestige multiplier per modifier point |

Equipment bonuses are added on top of your character's base attributes when calculating combat stats.

## Affixes

Affixes are special properties that provide percentage-based or flat bonuses. Higher rarity items have more affixes with higher values.

| Affix | Effect | Notes |
|-------|--------|-------|
| Damage % | Multiplies your total damage | Stacks multiplicatively across items |
| Crit Chance | Adds flat crit % | Stacks additively |
| Crit Multiplier | Increases crit damage beyond 2.0x | Stacks additively |
| Attack Speed | Reduces time between your attacks | Stacks additively |
| HP Bonus | Adds flat max HP | Stacks additively |
| Damage Reduction | Multiplies your defense | Stacks multiplicatively |
| HP Regen | Speeds up post-combat HP regeneration | Stacks additively |
| Damage Reflection | Reflects % of damage taken back to attacker | Stacks additively |
| XP Gain | Multiplies XP earned | Stacks multiplicatively |

### Affix Scaling

Affix values scale with both item level and tier, just like attribute bonuses. A T9 ilvl 100 item (Zone 10) has 4x the affix values of a T9 ilvl 10 item (Zone 1). A T0 item has only 40% of a T9 item's affix values at the same ilvl.

## Item Level (ilvl)

Items have an item level determined by the zone they drop in: **ilvl = zone number x 10**

The ilvl multiplier scales all attribute bonuses and affix values on the item. This multiplier combines with the item's tier multiplier for the final stat values:

| Zone | ilvl | ilvl Mult | With T9 (1.00x) | With T0 (0.40x) |
|------|------|-----------|------------------|------------------|
| Zone 1 (Meadow) | 10 | 1.0x | 1.00x | 0.40x |
| Zone 2 (Dark Forest) | 20 | 1.33x | 1.33x | 0.53x |
| Zone 3 (Mountain Pass) | 30 | 1.67x | 1.67x | 0.67x |
| Zone 5 (Volcanic Wastes) | 50 | 2.33x | 2.33x | 0.93x |
| Zone 7 (Crystal Caverns) | 70 | 3.0x | 3.00x | 1.20x |
| Zone 10 (Storm Citadel) | 100 | 4.0x | 4.00x | 1.60x |

Between ilvl and tier, item power varies enormously. A T9 Rare always scores higher than a T0 Epic from the same zone. Zone progression and lucky tier rolls both matter for gear quality.

## How Items Drop

### From Regular Enemies

- **Base drop chance**: 15%
- **Prestige bonus**: +1% per prestige rank
- **Hard cap**: 25% maximum drop chance
- **Haven Trophy Hall**: Further increases drop rate
- **Rarity**: 60% Common, 28% Magic, 10% Rare, 2% Epic. **No Legendaries.**
- **Haven Workshop**: Multiplicative bonus on non-Common rarity rates
- **Prestige rarity bonus**: +0.5% per rank toward higher rarities (max +10%, reaches cap at P20)

### From Bosses

Bosses **always** drop an item. No Haven or prestige bonuses apply to boss rarity.

| Boss Type | Magic | Rare | Epic | Legendary |
|-----------|-------|------|------|-----------|
| Normal boss | 40% | 35% | 23% | 2% |
| Zone 10 final boss | 20% | 40% | 35% | 5% |

Bosses never drop Common items.

### From Fishing

Fish catches can drop items based on the fish's rarity:

| Fish Rarity | Item Drop Chance |
|------------|-----------------|
| Common | 5% |
| Uncommon | 5% |
| Rare | 15% |
| Epic | 35% |
| Legendary | 75% |

The item's rarity matches the fish's rarity. Item level is based on the zone you're in when you fish.

## Auto-Equip

When an item drops, the game automatically decides whether it's an upgrade by comparing power scores:

1. Each item has an intrinsic **power score** based mainly on its rarity, item level, and tier, plus a bonus for good rolls (see below)
2. The scoring is character-independent -- it doesn't consider your current build or attributes
3. If the new item's power score is higher than your current item in that slot, it's equipped automatically

You don't need to manage equipment manually. God (Mythic) items are never auto-replaced by lower rarity items.

### How Power Is Scored

**Power = rarity base x ilvl multiplier x tier multiplier x roll bonus**

| Rarity | Base |
|--------|------|
| Common | 10 |
| Magic | 20 |
| Rare | 35 |
| Epic | 55 |
| Legendary | 80 |
| God | 120 |

- **Roll bonus**: 1.0x to 1.25x, depending on how close the item's attributes and affixes are to the best it could have rolled. A missing affix counts as a zero roll.
- **All affix types count equally**: a great HP Bonus roll is worth as much as a great Damage % roll. If you want a particular affix, check the item's stats as well as its power.
- **Tier matters more than luck**: at the same rarity and item level, the worst T9 scores at least as high as the best T6.
- **God items** are scored as if they dropped at ilvl 500 and T9, so they sit above every possible drop.

## Vault Item Preservation

If you've built the [[Haven]] Vault, you can select equipment items to preserve across prestige resets. The Vault **remembers your item selections** between prestiges, so you don't need to re-select items each time. The number of items you can preserve depends on Vault tier (T1: 1 item, T2: 3 items, T3: 5 items).

## Item Salvage (Stormglass)

At P15+, non-equipped item drops are automatically salvaged into [[Stormglass]] currency. Higher rarity items yield more Stormglass:

| Item Rarity | Stormglass |
|------------|-----------|
| Common | 1 |
| Magic | 1 |
| Rare | 3 |
| Epic | 8 |
| Legendary | 25 |

God items are never salvaged.

## Equipment Power Display

The equipment panel header shows your total equipment power as `⚡BASE+BONUS`, where:

- **BASE** is the combined power score of all 7 equipped items
- **BONUS** is the total stat bonus from [[Soulforge]] enhancements across all 7 slots

Each individual slot also displays `[+N]` after its power value when that slot has been enhanced, so you can see exactly where your Soulforge investment is paying off.

## Storm Sigils

When you have sigils etched via the [[Stormglass|Stormglass Exchange]], they appear as a subsection inside the equipment panel, below your 7 equipment slots. A separator line divides gear from sigils:

```
├─ ⛆ Storm Sigils (3/5) ─────────┤
│ ⚡ Fury        +5% DMG       A  │
│ 🛡 Bulwark     +3% DEF       B  │
│ · empty                         │
│ 🔒 locked                       │
│ 🔒 locked                       │
```

- **Etched sigils** show their icon, name, value, and grade letter (S through F)
- **Empty slots** show `· empty` -- available for a new sigil
- **Locked slots** show `🔒 locked` -- unlock more slots through Stormglass progression
- You can have up to **5 sigil slots** total
- The sigil subsection only appears when at least one sigil is etched; otherwise the equipment panel shows just the 7 gear slots

See [[Stormglass]] for details on earning, etching, and upgrading sigils.

## Soulforge Enhancement

If you've unlocked the [[Soulforge]], you can enhance each equipment slot from +0 to +10. Enhancement multiplies the stat contributions of whatever item is in that slot, making even modest items significantly more powerful.

See [[Soulforge]] for details on enhancement levels, success rates, and costs.

## Related Pages

- [[Combat]] -- How equipment stats affect combat
- [[Zones and Progression]] -- Item level by zone
- [[Soulforge]] -- Enhancing equipment slots
- [[Stormglass]] -- Sigil etching and Stormglass currency
- [[Haven]] -- Trophy Hall (drop rate) and Workshop (rarity) bonuses
- [[Fishing]] -- Fishing item drops
