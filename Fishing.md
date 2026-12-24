# Fishing

Fishing is a separate progression track where your hero discovers fishing spots, catches fish for XP, finds item drops, and climbs through 40 ranks of angling mastery. At the highest ranks, you'll embark on a legendary hunt for the Storm Leviathan.

## Getting Started

Fishing spots are discovered randomly while your hero is adventuring. Each time you defeat an enemy, there's a 5% chance per kill that a fishing spot appears. Once discovered, your hero automatically begins a fishing session.

A single fishing session catches 3-8 fish before the spot is exhausted. Each fish goes through three phases:

1. **Casting** (0.5-1.5s) -- Your line hits the water
2. **Waiting** (1-8s) -- Patience...
3. **Reeling** (0.5-3s) -- Fish on! Reel it in

Fishing is fully automatic -- sit back and watch the catches roll in.

## Fish Rarity

Every fish you catch has a rarity that determines its XP reward:

| Rarity | Base Chance | XP Reward |
|--------|-----------|-----------|
| Common | 60% | 50-100 |
| Uncommon | 25% | 150-250 |
| Rare | 10% | 400-600 |
| Epic | 4% | 1,000-1,500 |
| Legendary | 1% | 3,000-5,000 |

As you rank up, your chances improve. Every 5 ranks, you get better odds at higher rarities (-2% Common, +1% Uncommon, +0.5% Rare, +0.3% Epic, +0.2% Legendary). Common fish never drop below 10% chance.

## Item Drops from Fishing

Rarer fish have a better chance of yielding equipment drops:

| Fish Rarity | Item Drop Chance | Item Rarity |
|------------|-----------------|-------------|
| Common | 5% | Common |
| Uncommon | 5% | Magic |
| Rare | 15% | Rare |
| Epic | 35% | Epic |
| Legendary | 75% | Legendary |

Items found through fishing scale to your current zone's item level, so fishing in higher zones yields stronger gear.

## Fishing Ranks

There are 40 fishing ranks across 8 tiers. Each rank has a unique title and requires catching a certain number of fish to advance.

| Tier | Ranks | Fish per Rank | Cumulative Fish | Rank Titles |
|------|-------|--------------|----------------|-------------|
| Novice | 1-5 | 100 | 500 | Bait Handler, Line Tangler, Nibble Watcher, Hook Setter, Line Caster |
| Apprentice | 6-10 | 200 | 1,500 | Pond Fisher, River Wader, Lake Lounger, Stream Reader, Net Weaver |
| Journeyman | 11-15 | 400 | 3,500 | Tide Reader, Reef Walker, Shell Seeker, Wave Rider, Current Master |
| Expert | 16-20 | 800 | 7,500 | Deep Diver, Trench Explorer, Abyssal Angler, Pressure Breaker, Storm Fisher |
| Master | 21-25 | 1,500 | 15,000 | Legend Hunter, Myth Seeker, Leviathan Lurer, Serpent Tamer, Kraken Caller |
| Grandmaster | 26-30 | 2,000 | 25,000 | Ocean Sage, Tidebinder, Depthless One, Sea Eternal, Poseidon's Chosen |
| Mythic | 31-35 | 4k-25k | 86,000 | Titan's Bane, World Fisher, Primordial Angler, Abyss Walker, Fate Weaver |
| Transcendent | 36-40 | 40k-250k | 701,000 | Void Fisher, Eternal Caster, Reality Bender, Cosmos Reeler, The Unchained |

**Important:** The base max rank is 30 (Grandmaster tier). To unlock ranks 31-40 (Mythic and Transcendent tiers), you need the **Fishing Dock T4** upgrade in [[Haven]], which raises the cap by 10.

## The Storm Leviathan

The Storm Leviathan is the ultimate fishing challenge -- a legendary creature that only the most dedicated anglers will ever face.

### Requirements
- Fishing Rank **40** (The Unchained)
- Requires [[Haven]] Fishing Dock T4

### The Hunt

The Storm Leviathan hunt is a progressive 10-encounter saga:

1. At rank 40, each time you catch a **Legendary** fish, there's a chance of a Leviathan encounter
2. Encounter chances follow a narrative arc -- rising as the beast grows bold, then falling as it becomes wary: 5%, 3%, 4%, 5%, 4%, 3%, 2%, 1.5%, 1%, 0.8%
3. For the first 10 encounters, the Leviathan escapes -- each encounter is a story moment
4. After 10 encounters, you gain a **25% catch chance** per Legendary fish
5. Catching the Storm Leviathan awards **10,000-15,000 XP**

### Storm Lure (Stormglass Consumable)

Tired of waiting for the Leviathan to show up? The **Storm Lure** is a one-use consumable available from the [[Stormglass]] Exchange for **50,000 Stormglass**. It boosts the chance that a Legendary fish triggers a Storm Leviathan encounter (or catch attempt, once you're past 10 encounters). During the first 10 encounters it stays active, building power with every near-miss, until an encounter fires.

**Requirements:**
- Fishing Rank **40** (The Unchained)
- 50,000 Stormglass
- No lure currently active
- Storm Leviathan not already caught

**How it works:**
- Purchase the Storm Lure from the Stormglass Exchange (4th option)
- While the lure is active, its bonus is added to the natural encounter chance (or the 25% catch chance, after 10 encounters) for every Legendary fish you catch. Your first lure starts at +0%, so one bought after all 10 encounters has no effect
- During the first 10 encounters, each Legendary caught *without* triggering an encounter adds **+0.5%** to the lure's chance (up to **+10%**) -- the lure isn't consumed by these misses, so it keeps building until the encounter fires
- The lure is consumed when an encounter triggers. After 10 encounters, it is consumed by the next Legendary's catch attempt, whether or not you land the Leviathan
- Each of the first 10 encounters triggered with a lure active grants a permanent **+1.5% tracking bonus** that carries over to all future lures. The +0.5% miss bonus does not carry over: it resets on each encounter and each lure purchase

The Storm Lure is especially useful during the later encounters (8th-10th) when natural trigger chances drop to 1% or below -- the longer the hunt drags on, the more the lure stacks the odds in your favor.

### Why It Matters

Catching the Storm Leviathan unlocks the path to **Stormbreaker**, the legendary weapon needed to challenge Zone 10's final boss. The full path is:

1. Reach Fishing Rank 40
2. Hunt and catch the Storm Leviathan (10+ encounters)
3. Build the **Storm Forge** in [[Haven]]
4. Forge **Stormbreaker**
5. Challenge the Zone 10 final boss

See [[Stormbreaker Path]] for the complete walkthrough.

## Haven Fishing Bonuses

The [[Haven]] provides several bonuses that make fishing faster and more rewarding:

| Haven Room | Bonus | T1 | T2 | T3 | T4 |
|-----------|-------|-----|-----|-----|-----|
| Garden | Fishing Timer Reduction | -10% | -20% | -40% | -- |
| Fishing Dock | Double Fish Chance | +25% | +50% | +100% | +10 Max Rank |

- **Garden** speeds up all fishing phases (cast, wait, reel), letting you catch fish faster
- **Fishing Dock** gives you a chance to catch two fish at once, and at T4, raises your max rank to 40

## Tips

- **Fish regularly.** Fishing XP adds up over time, and item drops from fishing can be excellent gear upgrades.
- **Build the Garden early.** The timer reduction makes fishing sessions noticeably faster.
- **Watch for Legendary catches.** They have a 75% chance to drop items and give the most XP.
- **Prioritize Fishing Dock T4.** It's the gateway to the Mythic and Transcendent tiers, and ultimately the Storm Leviathan.
- **Fish in high zones.** Item drops from fishing scale to your current zone, so fishing in Zone 10 gives ilvl 100 gear.

## Related Pages

- [[Haven]] -- Fishing-related Haven upgrades
- [[Stormbreaker Path]] -- The full Storm Leviathan to Stormbreaker journey
- [[Stormglass]] -- Storm Sigils can boost fishing speed (Sigil of the Tide), plus the Storm Lure consumable
- [[Equipment]] -- Item rarity and equipment
- [[Achievements]] -- Fishing rank milestones and catch achievements
