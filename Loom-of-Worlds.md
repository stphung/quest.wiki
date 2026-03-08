# Loom of Worlds

The Loom of Worlds is an endgame resource production and crafting system where you manage Extractors, build Refineries, and connect them with Pipes to create Factorio-style production chains. Resources flow through your network, combining via recipes to produce higher-tier materials needed to sustain **Woven Patterns** -- the Loom's progression milestones.

## Discovery

The Loom of Worlds is discovered when you **open the Gateway** at Layer 30 of [[The Deep]]. The Gateway Expedition is a 48-hour high-risk mission that represents the deepest point in The Deep. Once the Gateway is opened, the Loom becomes available.

Press **L** from the main game screen to open the Loom overlay.

## How It Works

The Loom is a production chain puzzle. You have 6 fixed **Extractor** nodes that produce base resources automatically. You build **Refineries** that combine resources into higher-tier materials using recipes. **Pipes** connect nodes together, transporting resources from one to the next. The goal is to create efficient production networks that sustain **Woven Patterns** -- each pattern requires specific resources to be delivered at sufficient rates over time.

### Core Loop

1. **Extractors produce base resources** automatically based on their level
2. **Build Pipes** to transport resources between nodes
3. **Build Refineries** to process resources using recipes (combining two inputs into a higher-tier output)
4. **Sustain Woven Patterns** by delivering the required resources at the right rates
5. **Complete patterns** to unlock more Refinery tiers and capacity

## Archetype Selection

When you first open the Loom, you choose one of three archetypes that determines which two Extractors start active:

| Archetype | Starting Extractors | Nature |
|-----------|-------------------|--------|
| Burn Bright | Ember Spindle + Void Condenser | Heat + Void |
| Reach Wide | Reflection Lens + Memory Archive | Form + Pattern |
| Run Deep | Silence Well + Resonance Forge | Stillness + Vibration |

All 6 Extractors eventually become available regardless of your choice. The archetype affects your early production priorities and which patterns you can complete first.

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

Extractors produce resources automatically at a rate determined by their level. Higher-level extractors produce faster.

## Resources

Resources come in three tiers:

**Base Resources** (6 types) -- Produced directly by Extractors:
- Ember, Reflection, Void Essence, Memory, Silence, Resonance

**Confluence Resources** (3 types) -- Created by combining base resources in Refineries:
- Forged Light, Echo Glass, Stillborn Song

**Reaction Products** (4 types) -- Advanced materials from further refinery processing:
- Condensed Ember, Ember Echo, Purified Void, Woven Reality

## Refineries

Refineries are player-built processing nodes. Each Refinery is locked to a single **recipe** when built and converts two input resources into one output resource.

### Building Refineries

Refineries are gated by completed Woven Patterns and cost resources to build:

| Tier | Gate | Resource Cost |
|------|------|---------------|
| T1 | 1 pattern complete | 25 of input resource |
| T2 | 6 patterns complete | 15 of input resource |
| T3 | 12 patterns complete | 10 of input resource |

The maximum number of Refineries you can have equals the number of completed Woven Patterns (up to 18).

New Refineries have a short construction period before they become operational.

### Stall Detection

If a Refinery's output buffer is full and it has no outgoing Pipes to drain it, the Refinery will **stall** -- it stops processing until the blockage is cleared. Build outgoing Pipes or consume the output with Woven Patterns to keep things flowing.

## Pipes

Pipes are the connections that transport resources between nodes. Each Pipe links a source node (Extractor or Refinery) to a destination node (Refinery or Pattern).

### Pipe Features

- **Tiers**: Pipes can be upgraded to increase throughput
- **Split Ratios**: When a node has multiple outgoing Pipes, you can control how output is distributed between them
- **Construction**: New Pipes have a short construction delay before becoming active

### Flow Simulation

Every game tick, resources flow through the pipe network:
1. Extractors produce resources into their output buffers
2. Pipes move resources from source buffers to destination buffers at their flow rate
3. Refineries consume input resources and produce output resources
4. Woven Patterns accumulate delivered resources toward their completion thresholds

## Woven Patterns

Woven Patterns are the Loom's progression milestones. There are **18 patterns** organized into three arcs:

### Teaching Arc (Patterns 1-6)

Early patterns that teach the basics of production chains:
- **First Thread** -- Simple single-resource pattern
- **The Bridge** -- Multi-resource pattern
- **Long Road** -- Extended sustain challenge
- **Balancing Act** -- Three-resource balancing
- **Full Circle** -- All six base resources
- **The Catalyst** -- First reaction product required

### Mastery Arc (Patterns 7-12)

Intermediate patterns that require refined resources:
- **Crossed Streams** -- Multiple reaction products
- **The Diversion** -- Confluence + base resource mix
- **Three Confluences** -- All three confluence resources
- **Pressure Test** -- High-volume confluence production
- **The Bottleneck** -- Single high-demand resource
- **Shifting Gears** -- Efficient reconfiguration challenge

### Endgame Arc (Patterns 13-18)

Advanced patterns that demand mastery of the full production chain:
- **Harmony** -- Massive quantities of all base resources
- **The Triad** -- All base and confluence resources together
- **Razor's Edge** -- Precision high-volume confluence
- **Resonance Cascade** -- Extreme single-resource demand
- **The Unraveling** -- Woven Reality (highest-tier resource)
- **Mended Loom** -- The final pattern, requiring everything at scale

Completing patterns unlocks more Refinery capacity and higher Refinery tiers, creating a satisfying feedback loop of expanded capability.

## Views

The Loom overlay has three views, cycled with **Tab**:

| View | What It Shows |
|------|---------------|
| **Flow View** | 2D grid showing all Extractors (top) and Refineries (below) with Pipe connections |
| **List Detail** | Vertical list of all nodes with a detail panel showing stats and buffers |
| **Codex** | Recipe book showing discovered recipes and Woven Pattern progress |

## Persistence

Loom state is saved to `~/.quest/loom.json` and persists across prestige. All Extractors, Refineries, Pipes, and pattern progress carry over permanently.

## Tips

- **Start simple.** Your first few patterns only need base resources. Get comfortable with Pipes and flow before building Refineries.
- **Watch for stalls.** A stalled Refinery means resources are backing up. Either add an outgoing Pipe or reduce input flow.
- **Plan your layout.** Refineries require specific input resources. Think about which recipes you need before building, since each Refinery is locked to its recipe.
- **Pipe split ratios matter.** When one Extractor feeds multiple destinations, adjust split ratios to ensure each destination gets enough resources.
- **Complete patterns to expand.** Each completed pattern lets you build one more Refinery. The early patterns are quick wins that unlock more production capacity.
- **The final pattern is the ultimate challenge.** Mended Loom requires massive quantities of every resource type, demanding a well-optimized production network.

## Related Pages

- [[The Deep]] -- Gateway at Layer 30 unlocks the Loom
- [[Controls and UI]] -- Loom overlay keyboard shortcuts
- [[Strategy Guide]] -- Endgame progression including the Loom
- [[Achievements]] -- Progression milestones
