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

Items come in 6 rarity tiers, each with more attribute bonuses and affixes than the last:

| Rarity | Attribute Rolls | Affixes | Notes |
|--------|----------------|---------|-------|
| Common | 1 attribute | 0 | Basic stat stick |
| Magic | 1-2 attributes | 1 | One special property |
| Rare | 2-3 attributes | 2-3 | Solid all-around |
| Epic | 3-4 attributes | 3-4 | Multiple strong bonuses |
| Legendary | 4-6 attributes | 4-5 | Best possible gear |
| God | Fixed | Fixed | Unique endgame items with passives |

Higher rarity items have more bonus points distributed across their attributes and stronger affix values.

## God Items

Three legendary items from Norse mythology sit above Legendary as the ultimate endgame gear. Each has fixed attributes, a unique combat passive, and a +40% XP bonus.

| Item | Slot | Attributes | Passive | Special |
|------|------|-----------|---------|---------|
| **Asprika** | Armor | +40 CON, +20 WIS | **Divine Bulwark**: 30% damage reduction | Massive tankiness |
| **Sleipnir** | Boots | +40 DEX, +20 WIS | **Windborne**: 100% attack speed | Also reduces regen delay, dungeon travel, and fishing timers by 50% |
| **Megingjord** | Ring | +40 STR, +20 CON | **Giant's Might**: 150% damage bonus | Raw damage powerhouse |

God items are never auto-replaced by regular items of any rarity. The discovery and forging system for God items is coming in a future update.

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

Affix values scale with item level, just like attribute bonuses. An ilvl 100 item (Zone 10) has 4x the affix values of an ilvl 10 item (Zone 1).

## Item Level (ilvl)

Items have an item level determined by the zone they drop in: **ilvl = zone number x 10**

The ilvl multiplier scales all attribute bonuses and affix values on the item:

| Zone | ilvl | Stat Multiplier |
|------|------|----------------|
| Zone 1 (Meadow) | 10 | 1.0x |
| Zone 2 (Dark Forest) | 20 | 1.33x |
| Zone 3 (Mountain Pass) | 30 | 1.67x |
| Zone 5 (Volcanic Wastes) | 50 | 2.33x |
| Zone 7 (Crystal Caverns) | 70 | 3.0x |
| Zone 10 (Storm Citadel) | 100 | 4.0x |

This means a Common item from Zone 10 can be better than a Rare item from Zone 1. Zone progression matters enormously for gear quality.

## How Items Drop

### From Regular Enemies

- **Base drop chance**: 15%
- **Prestige bonus**: +1% per prestige rank
- **Hard cap**: 25% maximum drop chance
- **Haven Trophy Hall**: Further increases drop rate
- **Rarity**: 60% Common, 28% Magic, 10% Rare, 2% Epic. **No Legendaries.**
- **Haven Workshop**: Shifts rarity toward higher tiers
- **Prestige rarity bonus**: +1% per rank toward higher rarities (max +10%)

### From Bosses

Bosses **always** drop an item. No Haven or prestige bonuses apply to boss rarity.

| Boss Type | Magic | Rare | Epic | Legendary |
|-----------|-------|------|------|-----------|
| Normal boss | 40% | 35% | 20% | 5% |
| Zone 10 final boss | 20% | 40% | 30% | 10% |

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

When an item drops, the game automatically decides whether it's an upgrade using a weighted scoring system:

1. Each item is scored based on its attribute bonuses, affix values, and how well they match your character's current build
2. Attributes that your character already has high values in are weighted more heavily (reinforcing your natural strengths)
3. If the new item scores higher than your current item in that slot, it's equipped automatically

You don't need to manage equipment manually. The auto-equip system is smart enough to value damage affixes highly for offense-focused builds and HP/defense for tankier builds.

### Affix Score Weights

The auto-equip system values affixes at different weights:

| Affix | Weight | Priority |
|-------|--------|----------|
| Damage % | 2.0x | Highest |
| Crit Chance | 1.5x | High |
| Crit Multiplier | 1.5x | High |
| Damage Reduction | 1.3x | Medium-High |
| Attack Speed | 1.2x | Medium |
| HP Regen | 1.0x | Medium |
| XP Gain | 1.0x | Medium |
| Damage Reflection | 0.8x | Low |
| HP Bonus | 0.5x | Lowest |

Offensive affixes are valued more highly than defensive ones, reflecting the fact that killing enemies faster is generally more valuable than surviving longer.

## Soulforge Enhancement

If you've unlocked the [[Soulforge]], you can enhance each equipment slot from +0 to +10. Enhancement multiplies the stat contributions of whatever item is in that slot, making even modest items significantly more powerful.

See [[Soulforge]] for details on enhancement levels, success rates, and costs.

## Related Pages

- [[Combat]] -- How equipment stats affect combat
- [[Zones and Progression]] -- Item level by zone
- [[Soulforge]] -- Enhancing equipment slots
- [[Haven]] -- Trophy Hall (drop rate) and Workshop (rarity) bonuses
- [[Fishing]] -- Fishing item drops
