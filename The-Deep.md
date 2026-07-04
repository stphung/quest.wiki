# The Deep

The Deep is an endgame mercenary expedition system where you recruit and manage a company of mercenaries, sending squads on long-duration missions into a vast underground labyrinth. It unlocks at **Prestige 15+** alongside Soulforge.

Unlike other systems in Quest that operate on a seconds-to-minutes timescale, The Deep runs on **real-time wall-clock hours**. Missions take 2 to 24 hours and progress even while the game is closed. Each prestige cycle represents a new generation of mercenaries inheriting the maps, outposts, and infrastructure left behind by those who came before.

## Discovery

The Deep is discovered when you defeat **The Endless** (the Zone 11 cycle boss) for the first time at **Prestige 15 or higher**. Unlike Haven and Soulforge which use per-tick random discovery rolls, The Deep uses a deterministic boss-kill trigger -- it's guaranteed on your first Expanse cycle boss kill at P15+.

When you discover The Deep, you're given **3 starter mercenaries** -- a Vanguard, a Scout, and a Medic -- and your guild begins as **Freelancers** (Guild Rank 1).

## How It Works

The core gameplay loop is straightforward:

1. **Recruit mercenaries** to build your roster
2. **Choose a mission** from the available pool
3. **Assign a squad** of mercs to the mission
4. **Wait** (missions run in real time, including while the game is closed)
5. **Collect results** -- earn Warband Marks, gain merc XP, push deeper
6. **Invest** in infrastructure, recruit more mercs, and repeat

Press **D** from the main game screen to open The Deep overlay. The overlay is organized into 5 top-level tabs that you navigate with **Left/Right** arrow keys. Each tab shows a dynamic count badge:

| Tab | Badge | What It Shows |
|-----|-------|---------------|
| **Layers** | Deepest layer (L7) | Layer map with infrastructure, familiarity, and fracture unlock progress |
| **Active** | Active/max missions (2/3) | Active missions with progress bars, pending results, and check-in events |
| **Deploy** | Available count (5) | Available missions to start and squad assignment |
| **Roster** | Alive/max mercs (5/7) | Your mercenary company with stats, status, and level progress |
| **Recruit** | Candidate count (3) | Daily recruit pool -- hire new mercs with Warband Marks |

Check-in events appear as a yellow badge on the Active tab when pending. Press **?** from any tab to toggle the help panel.

## Mercenaries

Your mercenaries are the heart of The Deep. Each merc has a name, an archetype, three stats, and a level.

### Archetypes

There are 5 mercenary archetypes, each with distinct strengths:

| Archetype | Role | Strengths | Unlock |
|-----------|------|-----------|--------|
| **Vanguard** | Frontline tank | High Power and Resilience | Guild Rank 1 |
| **Scout** | Recon specialist | High Expertise, reveals events early | Guild Rank 1 |
| **Arcanist** | Elemental specialist | Highest Expertise, counters hazards | Guild Rank 2 |
| **Medic** | Healer | Highest Resilience, reduces injuries | Guild Rank 1 |
| **Saboteur** | Trap specialist | Speeds missions, unlocks alternate routes | Guild Rank 3 |

### Stats

Every merc has three core stats:

- **Power** -- Raw combat effectiveness. Determines whether your squad can handle tough missions.
- **Resilience** -- Survival chance when things go wrong. Reduces injury severity and prevents merc loss.
- **Expertise** -- Bonus to mission-specific tasks. Helps with check-in events and auto-resolve.

Stats scale with level and vary by archetype. Mercs also have a **quality tier** (Common, Uncommon, Rare, or Elite) that affects their base stat spread.

### Leveling

Mercenaries gain XP by completing missions. Each level grants stat increases based on their archetype's growth rates. The XP curve scales with level -- early levels come quickly, later levels require more missions.

Max merc level is 20. A level 10 Vanguard will have roughly triple the stats of a freshly recruited one.

### Injuries

Risky missions (Recon, Expedition, Breakthrough) can injure your mercs. Injured mercs can't go on missions until they recover:

- **Light injury** -- 4-8 hours to recover
- **Moderate injury** -- 8-12 hours to recover
- **Severe injury** -- 12-16 hours to recover

Recovery is wall-clock time, not mission count -- an injured mercenary heals whether or not you send others on missions, and even while you're offline.

In the worst case, a merc can be **permanently lost**. Medics in the squad reduce injury severity and help prevent losses.

### Recruitment

New mercs are available from a **daily recruit pool** that refreshes every 24 hours. The pool size and quality improve with guild rank:

| Guild Rank | Pool Size | Quality Range |
|------------|-----------|---------------|
| 1 (Freelancers) | 3 | Common only |
| 2 (Company) | 4 | Common - Uncommon |
| 3 (Battalion) | 4 | Common - Rare |
| 4 (Legion) | 5 | Uncommon - Elite |
| 5 (Vanguard) | 5 | Uncommon - Elite |

Recruiting costs **Warband Marks**. Better quality mercs cost more.

## Mission Types

There are 6 mission types, each with different durations, risks, and rewards:

| Mission Type | Duration | Risk | Layer | Purpose |
|-------------|----------|------|-------|---------|
| **Supply Run** | 1-6h | None | Cleared | Farm Warband Marks safely |
| **Recon** | 1-10h | Low | Frontier | Gather intel, reveal events |
| **Expedition** | 3-30h | Medium | Frontier | Primary progression missions |
| **Breakthrough** | 4-40h | High | Frontier | Unlock the next layer (once per layer) |
| **Construction** | 2-20h | None | Cleared | Build infrastructure on a layer |
| **Gateway Expedition** | 72h | High | Layer 30 | One-time mission to open the Gateway |

**Supply Runs** are your bread and butter -- safe missions on already-cleared layers that earn Warband Marks. Their launch cost scales with depth (5 + layer Warband Marks, so Layer 1 costs 6 Marks, Layer 10 costs 15, Layer 25 costs 30). You get **one free Supply Run per day** per character. **Recon** and **Expedition** missions push into frontier territory and carry risks but yield better rewards. **Breakthrough** missions are the big ones -- completing one clears a layer and unlocks the next.

### Mission Pool

Available missions refresh periodically. The pool draws from your current frontier and cleared layers, offering a mix of mission types appropriate to your progress.

### Duration Modifiers

Several factors reduce mission duration:

| Modifier | Reduction |
|----------|-----------|
| Outpost on the layer | -25% |
| Familiarity: Mapped | -15% |
| Familiarity: Familiar | -30% |
| Familiarity: Mastered | -45% |
| Bridge (per bridged layer below) | -2% each, capped at -30% |

These stack multiplicatively. An Outpost + Mastered familiarity + deep bridging can cut mission time by more than half. The Gateway Expedition is the lone exception -- it's always exactly 3 days and ignores every reduction.

## Layer Tiers

The Deep is divided into layers, grouped into 6 tiers of increasing difficulty:

| Tier | Layers | Name | Difficulty |
|------|--------|------|-----------|
| Shallows | 1-3 | The Shallows | Beginner |
| Warrens | 4-7 | The Warrens | Moderate |
| Hollows | 8-12 | The Hollows | Challenging |
| Sunken Reach | 13-18 | The Sunken Reach | Hard |
| Abyss | 19-25 | The Abyss | Very Hard |
| Void | 26+ | The Void | Infinite scaling |

Each layer has a unique theme name and a difficulty rating that determines the power thresholds for missions. The Void (Layer 26+) scales infinitely -- there's always another layer to push into.

### Familiarity

As you run missions on a layer, your **familiarity** with it increases (0-100%):

| Familiarity Level | Range | Benefit |
|-------------------|-------|---------|
| Unknown | 0-24% | No bonus |
| Mapped | 25-49% | -15% mission duration |
| Familiar | 50-74% | -30% mission duration |
| Mastered | 75-100% | -45% mission duration |

Different mission types contribute different amounts of familiarity:

| Mission Type | Familiarity Gain |
|-------------|-----------------|
| Supply Run | +2 |
| Recon | +5 |
| Expedition | +15 |
| Breakthrough | +15 |
| Construction | +5 |

## Guild Ranks

Your guild rank determines how many mercs you can have and how many missions you can run simultaneously. Guild rank **persists across prestiges** -- it's permanent progress.

| Rank | Name | Max Roster | Concurrent Missions | Unlock Requirement |
|------|------|-----------|--------------------|--------------------|
| 1 | Freelancers | 5 | 1 | Discovery |
| 2 | Company | 7 | 2 | Breakthrough Layer 3 |
| 3 | Battalion | 9 | 2 | Breakthrough Layer 7 |
| 4 | Legion | 12 | 3 | Breakthrough Layer 13 |
| 5 | Vanguard | 15 | 4 | Breakthrough Layer 19 |

Advancing in guild rank requires completing a Breakthrough mission on the required layer. Higher ranks unlock additional archetype recruitment (Arcanist at Rank 2, Saboteur at Rank 3).

**Bonus:** Breaking through Layer 3 grants an extra concurrent mission slot even before you formally reach Rank 2.

## Infrastructure

You can build **infrastructure** on cleared layers to provide permanent bonuses. Each layer supports all 4 infrastructure types, each buildable once. Infrastructure **persists across prestiges**.

| Infrastructure | Effect | Base Cost |
|----------------|--------|-----------|
| **Outpost** | -25% mission duration on this layer | 85 + 6 per layer |
| **Supply Cache** | Supply runs yield bonus Warband Marks | 110 + 7 per layer |
| **Watchtower** | Better intel, improved auto-resolve, +40 familiarity | 100 + 6 per layer |
| **Bridge** | -2% mission duration per bridged layer (cap 15, max -30%) | 140 + 7 per layer |

Infrastructure is built by sending **Construction** missions to cleared layers. Build costs scale with layer depth -- deeper layers cost more.

**Strategy tip:** Build Outposts on layers you farm frequently (for faster Supply Runs) and Bridges broadly across many layers for cumulative duration reduction (each bridged layer saves 2%, up to 15 bridges for a max of 30% total).

## Warband Marks

Warband Marks are The Deep's currency. You earn them primarily from missions (especially Supply Runs) and spend them on:

- **Recruiting** new mercenaries from the daily pool
- **Building infrastructure** on cleared layers
- **Upgrading guild rank** (when breakthrough requirements are met)

Warband Marks **persist across prestige** -- your balance carries over to the next cycle. Combined with the permanent infrastructure and guild rank you've built, this means your Deep progress compounds across prestige cycles.

## Check-In Events

During riskier missions (Recon, Expedition, Breakthrough), **check-in events** may fire at scheduled points. These are narrative moments where something happens mid-mission and you're asked to respond.

Each event presents 2-3 choices:

- A **safe choice** that costs extra time but avoids risk
- One or more **risky choices** that may save time or yield bonuses, but carry a chance of injury or merc loss
- Some choices are **archetype-gated** -- only available if your squad includes that archetype

**If you don't respond**, the event auto-resolves with the safe choice. The Deep never punishes you for being away -- it just takes the cautious path.

Events add a layer of decision-making on top of the time-management core. Having diverse squad compositions (especially Scouts and Saboteurs) gives you more event options.

## What Persists Across Prestige

The Deep uses a two-tier persistence model, and **both tiers survive prestige**:

| Data | Persistence Level | Survives Prestige? |
|------|------------------|-------------------|
| Guild rank (1-5) | Account | Yes |
| Cleared layers | Account | Yes |
| Infrastructure (Outpost, Cache, etc.) | Account | Yes |
| Layer familiarity | Account | Yes |
| Deepest layer reached | Account | Yes |
| Mercenary roster | Operational | Yes |
| Active missions | Operational | Yes |
| Warband Marks balance | Operational | Yes |
| Available mission pool | Operational | Yes |
| Recruit pool | Operational | Yes |

When you prestige, The Deep advances a **generation counter** and records stats from the current cycle, but all operational state (mercs, missions, marks, recruit pools) is preserved. Your mercenaries continue their careers across prestige cycles -- they are never wiped.

## Fracture Zone Unlocks

Deep layer breakthroughs don't just push you deeper -- they also unlock new combat zones on the surface. Each breakthrough at a milestone layer opens a **fracture chapter**, a set of 3-4 new zones with dramatically harder enemies. These zones also require a minimum prestige rank to access (dual-gating).

| Breakthrough Layer | Fracture Chapter | Zones Unlocked | Prestige Required | Ascension Unlocked |
|-------------------|-----------------|----------------|-------------------|--------------------|
| Layer 3 | Ch.1: The Red Fault | Zones 12-14 | P50 | [[Ascension]] I (2x) |
| Layer 7 | Ch.2: The Mirror Scar | Zones 15-17 | P75 | Ascension II (4x) |
| Layer 12 | Ch.3: The Black Mouth | Zones 18-20 | P100 | Ascension III (8x) |
| Layer 18 | Ch.4: The Hollow Throne | Zones 21-23 | P150 | Ascension IV (16x) |
| Layer 25 | Ch.5: The Wailing Reach | Zones 24-26 | P200 | Ascension V (32x) |
| Layer 30 | Ch.6: The Origin Wound | Zones 27-30 | P300 | Ascension VI (64x) |

Each breakthrough also unlocks the next [[Ascension]] level, which provides the combat power multiplier needed to survive the newly opened fracture zones. See [[Zones and Progression]] for full fracture zone details.

Beyond the fracture zones, completing Woven Patterns in the [[Loom of Worlds]] unlocks 20 additional **Loom zones** (Z31-50). See [[Zones and Progression]] for details.

## Power Cores

Deep layer breakthroughs also unlock **[[Power Cores]]** -- passive prestige rank generators. Each fracture milestone activates a Power Core that produces PR over real-time wall-clock hours, even while the game is closed. See [[Power Cores]] for full details.

| Core | Deep Layer | PR/Day |
|------|-----------|--------|
| I - Red Fault | 3 | 2 |
| II - Mirror Scar | 7 | 3 |
| III - Black Mouth | 12 | 5 |
| IV - Hollow Throne | 18 | 8 |
| V - Wailing Reach | 25 | 12 |
| VI - Origin Wound | 30 | 18 |

With all 6 cores active, you earn **48 PR/day** passively -- a significant boost to your prestige rank accumulation.

## Chrono Surge Acceleration

When you activate a **[[Stormglass|Chrono Surge]]** from the Stormglass Exchange, it doesn't just fast-forward combat -- it also **accelerates Deep mission timers** by the equivalent wall-clock time. A 1-hour Chrono Surge advances all active Deep missions by 1 hour of progress.

This means Chrono Surge is doubly valuable once you have The Deep: you get combat progression *and* mission completion in a single purchase. If a mission was 30 minutes from completing, a 1-hour surge will finish it. The Chrono Surge summary shows how many Deep missions were completed during the surge.

## The Gateway

At Layer 30, a special one-time mission becomes available: the **Gateway Expedition**. This is a 72-hour high-risk mission that opens the Gateway beneath the world -- the deepest point in The Deep. Opening the Gateway is one of the game's ultimate endgame achievements and also unlocks the [[Loom of Worlds]] -- a resource production chain system that represents the final progression frontier.

## Tips and Strategy

### Getting Started
- **Run Supply Runs early.** They're safe and build up your Warband Marks for recruitment and infrastructure.
- **Don't rush Breakthroughs.** Make sure your squad's combined Power exceeds the mission threshold before attempting one.
- **Recruit every cycle.** Fresh mercs are cheap and even Common-quality ones contribute to squad power.

### Building Your Roster
- **Diversify archetypes.** Vanguards for power, Medics for safety, Scouts for events, Saboteurs for speed.
- **Level your mercs.** A level 5 merc is significantly stronger than a level 1. Run easy missions to build XP.
- **Don't be afraid of injuries.** Light injuries heal quickly. Avoiding all risk means slower progress.

### Infrastructure Strategy
- **Outposts first** on layers you'll farm with Supply Runs. The 25% duration reduction pays for itself quickly.
- **Watchtowers** are great on frontier layers for the instant +40 familiarity bonus.
- **Bridges** shine when built broadly -- each bridged layer gives -2% mission duration (cap 15 bridges, max -30% total). Spread them across many layers for maximum effect.
- **Supply Caches** boost mark income from Supply Runs -- build them on your main farming layers.

### Prestige Cycle Strategy
- **Prestige doesn't kill your progress.** Everything in The Deep persists across prestiges -- guild rank, layers, infrastructure, mercs, marks, and missions all carry over.
- **Build infrastructure when you can.** It's permanent value that benefits every future mission on that layer.
- **Higher guild ranks compound.** More concurrent missions and better recruits mean faster progress each cycle.
- **Deeper layers yield more marks.** Push as deep as you can to maximize income.

### Advanced Tips
- **Build Bridges on cleared shallow layers.** Each bridged layer below your target shaves another -2% off mission duration (up to -30%), and the benefit is permanent across prestiges.
- **Stack duration modifiers.** Outpost + high familiarity + bridged layers compound multiplicatively, dramatically shortening deep missions.
- **Check-in events are optional but rewarding.** The risky choices can save hours on long missions if you have the right archetype.
- **The Void scales infinitely.** There's always another layer. Don't feel obligated to push past your comfort zone.

## See Also

- [[Strategy Guide]] -- General progression advice including The Deep
- [[Soulforge]] -- Equipment enhancement (also P15+)
- [[Haven]] -- Account-level base building
- [[Prestige]] -- Prestige system and what persists
- [[Ascension]] -- Combat power multiplier unlocked by Deep layer milestones
- [[Power Cores]] -- Passive PR generation unlocked by Deep layer milestones
- [[Zones and Progression]] -- Fracture zones unlocked by Deep breakthroughs
- [[Loom of Worlds]] -- Resource production system unlocked by opening the Gateway
- [[Achievements]] -- The Deep achievement category
- [[Controls and UI]] -- The Deep overlay keyboard shortcuts
