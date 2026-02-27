# Stormglass and Storm Sigils

Stormglass is a currency earned from completing [[Challenges|challenge minigames]]. It fuels the **Storm Sigils** system -- a set of 5 passive bonus slots that provide permanent combat and progression bonuses. Both systems are gated behind **Prestige 15+**.

## Earning Stormglass

Stormglass is earned from multiple sources:

- **Challenge wins** -- Win any challenge minigame. Higher difficulty awards more Stormglass. Losing or forfeiting grants nothing.
- **Item salvage** -- Salvaging unwanted equipment yields Stormglass.
- **Dungeon treasure** -- Treasure rooms in dungeons can contain Stormglass.
- **Soulforge consolation** -- Failed enhancement attempts at +5 or higher refund a portion as Stormglass.

You can view your current Stormglass balance in the stats panel and in the Stormglass Exchange overlay.

## The Stormglass Exchange

Press **G** during gameplay to open the Stormglass Exchange. It offers four options:

| Option | Cost | Effect |
|--------|------|--------|
| **Invoke Trial** | 3,000 SG | Immediately triggers a new challenge minigame |
| **Chrono Surge** | 500 / 2,000 / 8,000 / 16,000 SG | Accelerates game time for 15min / 1hr / 4hr / 8hr |
| **Etch Storm Sigils** | 25,000 SG per etch | Opens the sigil etching screen |
| **Storm Lure** | 50,000 SG | Guarantees Storm Leviathan encounters at fishing rank 40 |

**Invoke Trial** is useful when you want to grind Stormglass faster -- spend some to earn more. **Chrono Surge** provides a burst of accelerated progression at various price points and durations. **Storm Lure** is a one-use consumable that makes every Legendary fish trigger a Leviathan encounter -- see [[Fishing]] for details.

## Storm Sigils

Storm Sigils are passive bonus slots that persist across prestige resets. You can have up to **5 sigil slots**, each containing one etched sigil that provides a permanent percentage-based bonus.

### Unlocking Slots

Sigil slots must be unlocked with Stormglass before you can etch sigils into them. Each successive slot costs more:

| Slot | Unlock Cost |
|------|------------|
| 1st | 25,000 SG |
| 2nd | 50,000 SG |
| 3rd | 100,000 SG |
| 4th | 200,000 SG |
| 5th | 400,000 SG |

### Etching Sigils

Once a slot is unlocked, you can etch a sigil into it for **25,000 Stormglass**. Etching presents you with **3 randomly rolled sigils** -- you pick the one you want. Each sigil has a random effect type drawn from the daily rotation pool and a random value within that effect's range.

You can re-etch (reroll) a slot at any time for the same flat cost of **25,000 Stormglass** per attempt.

### Daily Rotation

The available sigil effect pool **changes daily**. Each day, 5 of the 11 possible effect types are available for etching. The rotation is deterministic -- the same day always offers the same pool. Check the Stormglass Exchange to see today's available sigil types.

If you're looking for a specific effect type, check back on different days until it appears in the daily rotation.

### Sigil Effect Types

There are 11 possible sigil effects, each with a value range:

| Sigil | Effect | Range | Description |
|-------|--------|-------|-------------|
| Sigil of Wisdom | +XP% | 5-25% | Bonus XP from all sources |
| Sigil of Fury | +Damage% | 3-15% | Bonus damage dealt |
| Sigil of the Bulwark | +DR% | 1-5% | Damage reduction |
| Sigil of Precision | +Crit% | 2-8% | Bonus critical hit chance |
| Sigil of Fortune | +Drop Rate% | 2-10% | Increased item drop rate |
| Sigil of Vitality | +Max HP% | 3-15% | Bonus maximum HP |
| Sigil of the Tide | +Fishing Speed% | 5-25% | Faster fishing sessions |
| Sigil of Echoes | +Offline XP% | 5-20% | Bonus offline XP accumulation |
| Sigil of Swiftness | +Attack Speed% | 2-10% | Faster attack intervals |
| Sigil of the Twin Strike | +Double Strike% | 1-5% | Chance for bonus attacks |
| Sigil of Renewal | -Regen Delay% | 2-10% | Faster HP regeneration between fights |

Multiple sigils of the same type stack additively (e.g., two +10% XP sigils give +20% XP total).

### Sigil Grades

Every rolled sigil receives a **grade** based on where its value falls within the possible range (percentile quality). Grades use an exponential distribution, so higher grades are exponentially rarer:

| Grade | Rarity |
|-------|--------|
| S+, S, S- | Exceptional (top ~4%) |
| A+, A, A- | Excellent (~8-15%) |
| B+, B, B- | Good (~15-25%) |
| C+, C, C- | Average (~25-40%) |
| D+, D, D- | Below average (~20-35%) |
| E+, E, E- | Poor (~10-20%) |
| F+, F, F- | Weak (bottom ~10%) |

Grades are displayed with color coding -- S-tier sigils glow gold while lower grades use progressively cooler colors. A sigil's grade is purely informational; it indicates how close the rolled value is to the maximum for that effect type.

## Strategy

### Early Stormglass (P15-P20)

- Unlock your **first slot** (25,000 SG) as soon as possible. Even a mediocre sigil provides a meaningful bonus.
- Prioritize **XP%** or **Damage%** sigils for maximum progression impact.
- Don't chase S-grade sigils early. A B-grade XP sigil is better than no sigil at all.

### Mid-Game (P20-P30)

- Work on unlocking **slot 2** (50,000 SG) and **slot 3** (100,000 SG).
- Start being selective about sigil types. Damage%, XP%, and Crit% are generally the strongest picks.
- Use **Invoke Challenge** to convert spare Stormglass into more challenges for faster grinding.

### Endgame (P30+)

- Unlock all **5 slots** (total: 775,000 SG across all unlocks).
- Reroll for **A-grade or higher** sigils in your most important slots.
- Diversify your sigil bonuses: a mix of Damage%, Crit%, Attack Speed%, and Drop Rate% gives you well-rounded power.
- Watch the daily rotation for rare effect types you need.

## Tips

- **Check the daily rotation.** The pool changes every day, so a sigil type you need might appear tomorrow.
- **Don't reroll too aggressively.** Each reroll costs 25,000 SG. A B-grade sigil is still valuable.
- **Prioritize slot unlocks over rerolls.** Having 5 mediocre sigils is better than 1 perfect sigil in most cases.
- **Use Invoke Trial wisely.** At 3,000 SG per challenge, it's an efficient way to grind when you have spare currency.

## Related Pages

- [[Challenges]] -- Earn Stormglass from challenge wins
- [[Soulforge]] -- Separate enhancement system, also at P15+
- [[Haven]] -- Account-level bonuses
- [[Strategy Guide]] -- Endgame optimization advice
- [[Controls and UI]] -- Stormglass Exchange keyboard shortcuts
