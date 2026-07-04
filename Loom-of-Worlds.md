# Loom of Worlds

The Loom of Worlds is an endgame resource production and crafting system where you manage Extractors, build Shuttles, and wire up direct-pull production chains. Resources flow through your network, combining via recipes to produce higher-tier materials needed to sustain **Woven Patterns** -- the Loom's progression milestones. Complete all 28 patterns to unlock WR-to-PR conversion and push into Loom Zones 31-50.

## Discovery

The Loom of Worlds is discovered when you **open the Gateway** at Layer 30 of [[The Deep]]. The Gateway Expedition is a 72-hour high-risk mission that represents the deepest point in The Deep. Once the Gateway is opened, the Loom becomes available.

Press **L** from the main game screen to open the Loom overlay.

## How It Works

The Loom is a production chain puzzle. You have 6 fixed **Extractor** nodes that produce base resources automatically. You build **Shuttles** -- recipe-locked processing nodes -- that pull directly from declared sources to combine resources into higher-tier materials. The goal is to create efficient production networks that sustain **Woven Patterns**, each requiring specific resources to be delivered at sufficient rates over time.

### Core Loop

1. **Extractors produce base resources** automatically based on their level
2. **Build Shuttles** to process resources using recipes (combining two inputs into a higher-tier output)
3. **Shuttles pull directly** from their declared sources -- no discrete pipe objects to manage
4. **Sustain Woven Patterns** by delivering the required resources at the right rates
5. **Complete patterns** to unlock more Shuttle capacity and higher tiers

## Extractors

The 6 fixed Extractor nodes each produce a unique base resource:

| Extractor | Resource | Nature |
|-----------|----------|--------|
| Ember Spindle | Ember | Heat |
| Reflection Lens | Reflection | Form |
| Void Condenser | Void Essence | Void |
| Memory Archive | Memory | Pattern |
| Silence Well | Silence | Stillness |
| Resonance Forge | Resonance | Vibration |

Extractors produce resources automatically at **25 units/hour** at level 1. Higher levels increase the rate via a multiplier: `1.0 + (level - 1) x 0.5` (level 2 = 1.5x, level 3 = 2.0x, ... level 20 = 10.5x).

Only one Extractor (Ember Spindle) starts unlocked. The other 5 unlock as neighbors -- when an active Extractor's buffer reaches 50% capacity, its two cycle-neighbors begin accumulating unlock progress. After 2 hours of accumulated overflow, the neighbor unlocks and starts producing.

### Extractor Upgrades

Upgrading an Extractor increases its production rate but triggers a **lockout period**: the Extractor produces nothing for `level x 2 hours` (upgrading to level 2 = 2h lockout, level 3 = 4h, etc.). Additionally, 50% of the Extractor's buffer capacity is consumed when the upgrade begins. Maximum level is 20.

## Resources

Resources come in three tiers:

**Base Resources** (6 types) -- Produced directly by Extractors:
- Ember, Reflection, Void Essence, Memory, Silence, Resonance

**Confluence Resources** (3 types) -- Created by combining base resources in Shuttles:
- Forged Light, Echo Glass, Stillborn Song

**Reaction Products** (4 types) -- Advanced materials from further Shuttle processing:
- Condensed Ember, Ember Echo, Purified Void, Woven Reality

## Shuttles

Shuttles are player-built, recipe-locked processing nodes. Each Shuttle is locked to a single **recipe** when built and converts two input resources into one output resource. Instead of discrete pipe connections, Shuttles pull directly from their declared sources each tick.

### Building Shuttles

Shuttles are gated by completed Woven Patterns and cost resources to build:

| Tier | Patterns Required | Resource Cost |
|------|-------------------|---------------|
| T1 | 1 pattern complete | 250 of input resource |
| T2 | 8 patterns complete | 150 of input resource |
| T3 | 15 patterns complete | 100 of input resource |

Shuttle capacity unlocks in steps as you complete Woven Patterns:

| Patterns Completed | Shuttle Slots |
|--------------------|---------------|
| 0 | 0 |
| 1-3 | 1 |
| 4-7 | 2 |
| 8-11 | 3 |
| 12-14 | 4 |
| 15+ | 5 (max) |

New Shuttles have a construction period before they become operational: T1 = 2 hours, T2 = 4 hours, T3 = 6 hours.

### Direct-Pull System

Shuttles declare their sources when built. Each tick, a Shuttle pulls resources directly from those sources -- there are no separate pipe objects to build or manage.

**Source restrictions by tier:**
- **T1 Shuttles** can only pull from Extractors
- **T2 Shuttles** can pull from Extractors or T1 Shuttles
- **T3 Shuttles** can pull from Extractors, T1 Shuttles, or T2 Shuttles

Processing happens in tier order (T1 first, then T2, then T3), so lower-tier output is available for higher-tier consumption within the same tick.

### Contention

If multiple Shuttles share the same source, the source's available buffer is split equally among all consumers. Plan your network to avoid too many Shuttles competing for the same Extractor or lower-tier Shuttle.

### Shuttle Upgrades

Shuttles can be upgraded to increase their intake capacity. Each level adds 0.5x to the base multiplier (level 1 = 1.0x, level 2 = 1.5x, level 3 = 2.0x, and so on).

Maximum Shuttle level is gated by your [[Ascension]] tier:

| Ascension Level | Max Shuttle Level |
|-----------------|-------------------|
| 0-VI | 1 |
| VII | 3 |
| VIII | 5 |
| IX | 7 |
| X | 10 |

### Stall Detection

If a Shuttle's output buffer is full or its inputs cannot be sourced, the Shuttle will **stall** -- it stops processing until the blockage is cleared. Ensure downstream consumers are pulling output, or demolish and rebuild the Shuttle with better source assignments.

## Woven Patterns

Woven Patterns are the Loom's progression milestones. There are **28 patterns** organized into three arcs. Beyond those, a 29th pattern -- **The Eternal Weave** -- awaits: an endgame resource sink that never completes, so it isn't counted among the 28 completable patterns and simply keeps hungry weavers busy forever.

### Chapter I: The Awakening (Patterns 1-8)

Early patterns that teach the basics of production chains:

1. **First Thread** -- Simple single-resource introduction
2. **Still Waters** -- Learning resource flow
3. **Echoing Halls** -- Multi-source patterns
4. **Harmonic Pulse** -- Timing and rate management
5. **Mirror and Void** -- Dual-resource balancing
6. **Full Circle** -- All six base resources
7. **The Catalyst** -- First reaction product required
8. **Echo of Flame** -- Complex base resource combinations

### Chapter II: The Deepening (Patterns 9-16)

Intermediate patterns that require refined resources and efficient networks:

9. **Forged in Fire** -- High-volume base processing
10. **Glass Resonance** -- Confluence resource mastery
11. **The Unsung** -- Underused resource optimization
12. **Void Distillation** -- Advanced reaction products
13. **Crossed Streams** -- Multiple reaction products
14. **The Asymmetry** -- Uneven production balancing
15. **Pressure Test** -- High-volume confluence production
16. **Three Confluences** -- All three confluence resources

### Chapter III: The Unraveling (Patterns 17-28)

Advanced patterns that demand mastery of the full production chain:

17. **The Amplifier** -- Scaled-up production networks
18. **Purified Cascade** -- Multi-stage purification chains
19. **Resonance Cascade** -- Extreme single-resource demand
20. **First Weave** -- Introduction to Woven Reality
21. **The Unraveling** -- Woven Reality at sustained rates
22. **Grand Harmony** -- Massive quantities of all base resources
23. **The Knot** -- Complex interlocking dependencies
24. **Strange Alchemy** -- Unusual recipe combinations
25. **Refined Purpose** -- Peak efficiency challenge
26. **The Flood** -- Maximum throughput stress test
27. **Everything Flows** -- All resource types simultaneously
28. **Mended Loom** -- The final pattern, requiring everything at scale

Completing patterns unlocks more Shuttle capacity and higher Shuttle tiers, creating a satisfying feedback loop of expanded capability.

### How Patterns Work

Each pattern requires you to sustain specific resource production rates for a set duration (measured in hours). All requirements must be met **simultaneously** -- if even one resource drops below its threshold, no timers advance for any requirement. Individual requirements lock when their timer completes, so you can knock them off one by one as long as all remaining thresholds are met at the same time. Progress never decays; it simply pauses.

## Ascension Gates

[[Ascension]] tiers VII through X require Woven Pattern completion milestones:

| Ascension Tier | Patterns Required |
|----------------|-------------------|
| VII | 8 patterns |
| VIII | 16 patterns |
| IX | 22 patterns |
| X | 28 patterns |

## Loom Zones (31-50)

Completing Woven Patterns unlocks **Loom Zones** -- five new chapters of zone content beyond the Fracture regions. Loom zone enemies scale at **1.25x stats per zone** from Zone 30's base (compared to 1.6x for Fracture zones). Each chapter is triple-gated by patterns, [[Ascension]] tier, and [[Prestige]] rank:

| Chapter | Zones | Patterns | Ascension | Prestige |
|---------|-------|----------|-----------|----------|
| Ch.7: Thread Wilds | Z31-34 | 4 | -- | P2,000 |
| Ch.8: Woven Frontier | Z35-38 | 8 | VII | P5,000 |
| Ch.9: The Unraveling | Z39-42 | 16 | VIII | P15,000 |
| Ch.10: Grand Design | Z43-46 | 22 | IX | P30,000 |
| Ch.11: Final Weave | Z47-50 | 28 | X | P50,000 |

## WR-to-PR Generation

When all 28 Woven Patterns are complete, the Loom begins converting your **Weave Rate (WR)** into [[Prestige]] Ranks per hour. The conversion uses a self-multiplying formula:

> **PR/hr = WR/hr × (1 + WR/hr ÷ 100)**

Higher weave rates yield disproportionately more PR -- the multiplier grows with your WR. Some reference values:

| WR/hr | Multiplier | PR/hr |
|-------|-----------|-------|
| 10 | 1.10x | 11 |
| 50 | 1.50x | 75 |
| 100 | 2.00x | 200 |
| 131 | 2.31x | 303 |

This gives the Loom a powerful endgame purpose: a fully optimized production network generates passive PR income that scales with your investment.

## Graph View

The Loom overlay displays a **DAG graph** showing your entire production network. Extractors appear on the left, Shuttles in the middle layers (T1/T2/T3), and Pattern sinks on the right. Animated particles flow along edges to visualize live production rates. The bottom panel shows details for the selected node -- buffer levels, recipe info, or pattern progress.

## Persistence

Loom state is saved to `~/.quest/loom.json` and persists across prestige. All Extractors, Shuttles, and pattern progress carry over permanently.

## Tips

- **Start simple.** Your first few patterns only need base resources. Get comfortable with Shuttles and the direct-pull system before building complex chains.
- **Watch for stalls.** A stalled Shuttle means resources are backing up or inputs are starved. Check your source assignments and downstream consumers.
- **Mind contention.** When multiple Shuttles share a source, the buffer splits equally. Spread demand across Extractors or add intermediate Shuttles to avoid bottlenecks.
- **Plan your tiers.** T1 Shuttles only pull from Extractors, T2 can pull from T1, and T3 from T1/T2. Design your chain with this hierarchy in mind.
- **Upgrade strategically.** Shuttle upgrades increase intake capacity but are gated by Ascension tier. Push Ascension to unlock higher upgrade levels.
- **Complete patterns to expand.** Completing patterns unlocks more Shuttle slots (up to 5 at 15+ patterns). The early patterns are quick wins that unlock more production capacity.
- **Chase all 28 patterns.** Completing every pattern unlocks WR-to-PR conversion, Ascension X eligibility, and access to all Loom Zones through Z50.
- **The final pattern is the ultimate challenge.** Mended Loom requires massive quantities of every resource type, demanding a well-optimized production network.

## Related Pages

- [[The Deep]] -- Gateway at Layer 30 unlocks the Loom
- [[Ascension]] -- Tiers VII-X require pattern completion; gates Shuttle upgrade levels
- [[Prestige]] -- Loom Zones require high Prestige ranks; WR-to-PR generates passive PR
- [[Controls and UI]] -- Loom overlay keyboard shortcuts
- [[Strategy Guide]] -- Endgame progression including the Loom
- [[Achievements]] -- Progression milestones
