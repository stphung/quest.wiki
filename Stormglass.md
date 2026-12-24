# Stormglass

Stormglass is a character-level currency earned through gameplay, used at the **Stormglass Exchange** to invoke challenges on demand, fast-forward time, and activate powerful **Storm Sigils**. Stormglass persists across prestige resets but is tracked per character (not account-wide).

## Discovery

Stormglass is discovered automatically once you reach **Prestige 15** (P15). Before discovery, challenge rewards are displayed as XP% bonuses instead. Once discovered, you'll start earning Stormglass from all sources.

## Earning Stormglass

Stormglass is earned passively through several gameplay systems:

### Item Salvage

Non-equipped item drops are automatically salvaged into Stormglass:

| Item Rarity | Stormglass |
|------------|-----------|
| Common | 1 |
| Magic | 1 |
| Rare | 3 |
| Epic | 8 |
| Legendary | 25 |

### Dungeon Treasure Caches

Treasure rooms in [[Dungeons]] contain Stormglass caches based on dungeon size:

| Dungeon Size | Stormglass |
|-------------|-----------|
| Small | 5 |
| Medium | 15 |
| Large | 30 |
| Epic | 50 |
| Legendary | 75 |

### Soulforge Consolation

Failed [[Soulforge]] enhancements at +5 and above award consolation Stormglass:

| Target Level | Consolation |
|-------------|------------|
| +5 | 5 |
| +6 | 10 |
| +7 | 15 |
| +8 | 25 |
| +9 | 40 |
| +10 | 75 |

### Challenge Rewards

Winning [[Challenges]] awards Stormglass. Higher difficulties give more. Before Stormglass discovery, these rewards are shown as XP% bonuses instead.

## The Stormglass Exchange

Press **G** from the main game screen to open the Stormglass Exchange overlay. It has four options:

### Invoke Trial (3,000 Stormglass)

Instantly generates a challenge without waiting for random discovery. You're presented with 3 random challenge types to choose from (excluding any already pending, requires at least 3 available types). This bypasses the normal ~2 hour average discovery wait.

### Chrono Surge (500 -- 16,000 Stormglass)

Fast-forwards the game by simulating ticks. Your hero fights, earns XP, collects loot, and levels up at accelerated speed. A 10-second animation shows the progress with a live kill/level/item counter.

| Duration | Cost |
|---------|------|
| 15 minutes | 500 |
| 1 hour | 2,000 |
| 4 hours | 8,000 |
| 8 hours | 16,000 |

Chrono Surge also **accelerates [[The Deep]] mission timers** by the equivalent wall-clock time. A 4-hour surge advances all active Deep missions by 4 hours. Missions can complete during the surge and auto-resolve. After the surge completes, you see a summary of kills, levels gained, items equipped, and Deep missions completed.

**Overcharge:** If you have a **Sigil of Overcharge** etched, each surge has a 5-20% chance (depending on sigil grade) to trigger an Overcharge, adding 50% bonus ticks. The animation banner shifts to gold and displays "OVERCHARGE" when this procs.

**Note:** Stormglass salvage from item drops is suppressed during surge (items still drop and equip normally). Challenge discovery is also paused during surge.

### Storm Lure (50,000 Stormglass)

A one-use consumable that raises the chance of a Storm Leviathan encounter each time you catch a Legendary fish. It doesn't guarantee one. Requires fishing rank 40, no lure currently active, and that you haven't already caught the Storm Leviathan.

Your first lure starts at +0%. Each Legendary fish that doesn't trigger an encounter adds +0.5%, up to +10%, and the lure stays active until one does. Each encounter with a lure active also adds a permanent +1.5% tracking bonus to all your future lures.

Buy it while you still have encounters left. After all 10 you don't need one: every Legendary fish already has a 25% chance to be the Leviathan.

This is the most expensive single purchase in the Exchange, and it pays off slowly. It helps most in the later encounters, when the normal chance drops to 1% or below. See [[Fishing]] for the full Leviathan hunt details.

### Storm Sigils

Unlock, etch, and manage up to 5 persistent sigil slots that provide powerful percentage-based bonuses. See the Storm Sigils section below.

## Storm Sigils

Storm Sigils are persistent passive bonuses etched into sigil slots. They survive prestige resets and provide meaningful power boosts across combat, fishing, and progression.

### How Sigils Work

1. **Unlock a slot** by spending Stormglass
2. **Etch a sigil** from today's daily rotation pool (25,000 Stormglass per etch)
3. **Pick 1 of 3** randomly rolled sigils -- each with a random effect type and value
4. The sigil is permanently etched until you **reroll** it (same cost, same pick-1-of-3 process)

### Slot Unlock Costs

Slots get exponentially more expensive to unlock:

| Slot | Cost |
|------|------|
| 1st | 25,000 |
| 2nd | 50,000 |
| 3rd | 100,000 |
| 4th | 200,000 |
| 5th | 400,000 |

### Sigil Effect Types

There are 12 possible sigil effects. Each day, 5 of these are available in the **daily rotation**. The rotation changes at midnight UTC and is deterministic (the same day always offers the same pool).

| Sigil Name | Effect | Range |
|-----------|--------|-------|
| Sigil of Wisdom | +XP% | 5 -- 25% |
| Sigil of Fury | +Damage% | 3 -- 15% |
| Sigil of the Bulwark | +Damage Reduction% | 1 -- 5% |
| Sigil of Precision | +Crit Chance% | 2 -- 8% |
| Sigil of Fortune | +Drop Rate% | 2 -- 10% |
| Sigil of Vitality | +Max HP% | 3 -- 15% |
| Sigil of the Tide | +Fishing Speed% | 5 -- 25% |
| Sigil of Echoes | +Offline XP% | 5 -- 20% |
| Sigil of Swiftness | +Attack Speed% | 2 -- 10% |
| Sigil of the Twin Strike | +Double Strike% | 1 -- 5% |
| Sigil of Renewal | -Regen Delay% | 2 -- 10% |
| Sigil of Overcharge | +Chrono Overcharge% | 5 -- 20% |

### Sigil Grades

Each rolled sigil is assigned a grade from **F-** to **S+** (21 grades across 7 letter tiers). The grade indicates how good the roll is within the effect's range. Values are distributed on an exponential curve, so high grades (A+, S, S+) are rare and represent exceptional rolls.

### Daily Rotation

Each day, 5 of the 12 effect types are available. If you want a specific effect (like Damage or XP), you may need to wait for a day when it appears in the rotation. The Exchange shows today's available effects and a countdown to the next rotation.

### Visual Feedback

As your sigil grades improve, the Storm Sigils panel gains animated visual effects similar to [[Soulforge]] enhancements:

- **Background tint**: A faint storm-blue glow fills the panel background, intensifying with your total sigil grade score
- **Heat line**: A glowing electric blue line at the bottom of the panel
- **Rising motes**: Storm-themed particles drift upward, growing larger and brighter as your total grade score increases. At very high grade totals, motes leave trailing afterimages

These effects give you immediate visual feedback on the power of your sigil collection.

## Strategy

### Early Stormglass (P15-P20)

Focus on accumulating Stormglass naturally. Don't spend immediately -- the costs for sigil slots are high.

- **Invoke Trial** is the most cost-effective early spending option. At 3,000 Stormglass, it gives you extra challenge opportunities for prestige ranks and fishing ranks.
- **Chrono Surge** (15 min for 500 SG) is good value if you're idle and want to push progression.

### Mid Stormglass (P20-P30)

Start unlocking sigil slots. Your first 1-2 slots cost 25,000 and 50,000 Stormglass.

- **Prioritize damage and XP sigils** (Fury and Wisdom) for faster progression.
- **Don't chase S-grade rolls early.** A C-grade Sigil of Fury (+8% damage) is still meaningful. You can reroll later when you have surplus Stormglass.

### Late Stormglass (P30+)

With more slots unlocked and steady Stormglass income:

- **Unlock all 5 slots** for maximum bonus stacking.
- **Reroll for A/S grades** on your most important sigils.
- **Mix combat and utility sigils** -- combine Fury, Precision, and Wisdom for a balanced build.
- **Watch daily rotations** for the effects you want.

## Tips

- **Stormglass is per-character.** Each character has their own Stormglass balance and sigil configuration.
- **Sigils survive prestige.** Your etched sigils carry over when you prestige -- they're permanent power.
- **Check the daily rotation.** If today's pool doesn't have the effect you want, wait for tomorrow.
- **Invoke Trial stacks with natural discovery.** You can have both invoked and naturally discovered challenges pending.
- **Chrono Surge simulates real gameplay.** Your hero fights real enemies, drops real items, and gains real XP during a surge. It also accelerates all active Deep missions.
- **Chrono Surge + The Deep is powerful.** Once you have active Deep missions, every surge does double duty -- combat progression and mission advancement in one purchase.
- **Overcharge is free bonus.** If you have a Sigil of Overcharge etched, every surge has a chance to grant 50% extra duration at no additional cost.

## Related Pages

- [[Challenges]] -- Earning Stormglass through challenge wins
- [[Soulforge]] -- Consolation Stormglass from failed enhancements
- [[Dungeons]] -- Stormglass from dungeon treasure caches
- [[Prestige]] -- Stormglass unlocks at P15+
- [[Controls and UI]] -- Stormglass Exchange keybindings
- [[Strategy Guide]] -- Progression advice including Stormglass spending
