# Challenges

Challenges are player-controlled minigames that appear randomly as you adventure. They offer a break from idle combat with hands-on puzzles, strategy games, and action challenges -- each with rewards that boost your progression.

## Discovery

Challenges are discovered randomly during gameplay once you reach **Prestige 1** (P1). On average, a new challenge appears roughly every 2 hours of play. The [[Haven]] Library room increases your discovery rate (up to +50% at T3).

When a challenge is discovered, it appears in your **Challenge Menu**. You can accept or decline it at any time. Multiple challenges can be pending at once.

## Difficulty Levels

Every challenge comes in four difficulty tiers. Higher difficulty means tougher opponents or stricter win conditions, but better rewards.

| Difficulty | Description |
|-----------|-------------|
| Novice | Gentle introduction, forgiving conditions |
| Apprentice | A fair challenge for practiced players |
| Journeyman | Tough. Requires solid skill or strategy |
| Master | The hardest tier. Only for experts |

## Challenge Types

Quest features 14 different challenge minigames, split between strategy games, puzzles, and action games.

### Strategy Games

| Challenge | Board | Description |
|-----------|-------|-------------|
| **Chess** | 8x8 | Classic chess against an AI opponent (~500-1350 ELO across difficulties) |
| **Go** (Territory Control) | 9x9 | Capture territory on a Go board. AI uses Monte Carlo Tree Search |
| **Nine Men's Morris** | 24-point board | Place and move pieces to form mills. Three game phases |
| **Gomoku** (Five in a Row) | 15x15 | Get five stones in a row before the AI does |

### Puzzles

| Challenge | Grid | Description |
|-----------|------|-------------|
| **Trap Detection** (Minesweeper) | 9x9 to 20x16 | Classic mine-clearing logic puzzle with 4 grid sizes |
| **Rune Deciphering** | 4-6 slots | Mastermind-style deduction -- guess the hidden rune sequence |
| **Sigil Matrix** (Sudoku) | 9x9 | Classic Sudoku -- fill every row, column, and 3x3 box with all 9 rune symbols |
| **Shard Fusion** | 4x4 | 2048-style tile merging -- slide and combine shards to reach the target value |
| **Runic Lights** | 3x3 to 6x6 | Lights Out puzzle -- toggle runes to extinguish all lights (toggling flips neighbors too) |
| **Vault Warden** | Variable | Sokoban-style puzzle -- push crates onto goal positions. Plan carefully; crates can't be pulled |

### Action Games

| Challenge | Area | Description |
|-----------|------|-------------|
| **Serpent's Path** (Snake) | 26x26 | Guide a growing serpent to collect food. Speed increases with difficulty |
| **Skyward Gauntlet** (Flappy Bird) | 50x18 | Navigate through pipe obstacles with gravity physics. 3 lives |
| **Containment Breach** (JezzBall) | 34x22 | Build walls to contain bouncing balls. Capture enough area to win |
| **Sigil Surge** (Runic Shift) | 6x12 | Match colored rune panels as blocks rise from below. Chain combos for bonus points |

## Controls

All challenges use similar controls:

- **Arrow keys** -- Move cursor / navigate
- **Enter** -- Select / confirm / place piece
- **Esc** (press once) -- Shows forfeit confirmation
- **Esc** (press twice) -- Confirms forfeit (counts as a loss)
- Any other key during forfeit prompt cancels it

Action games (Snake, Skyward Gauntlet, Containment Breach, Sigil Surge) run at ~60 FPS with real-time input. Puzzle games (Minesweeper, Rune Deciphering, Sigil Matrix, Shard Fusion, Runic Lights, Vault Warden) are turn-based.

## Rewards

Winning a challenge earns **[[Stormglass]]** currency (at Prestige 15+), plus prestige ranks and/or fishing ranks depending on the challenge and difficulty. Losing or forfeiting grants nothing. Below P15, challenge rewards are limited to prestige ranks and other bonuses.

### Stormglass Rewards by Challenge

Rewards vary by challenge type and difficulty:

| Challenge | Novice | Apprentice | Journeyman | Master |
|-----------|--------|------------|------------|--------|
| Chess | 1,000 | 2,500 | 5,000 | 12,500 |
| Go | 1,000 | 2,500 | 5,000 | 12,500 |
| Morris | 800 | 2,000 | 4,000 | 10,000 |
| Gomoku | 800 | 2,000 | 4,000 | 10,000 |
| Shard Fusion | 800 | 2,000 | 4,000 | 10,000 |
| Minesweeper | 500 | 1,200 | 2,500 | 6,000 |
| Flappy Bird | 500 | 1,200 | 2,500 | 4,000 |
| JezzBall | 500 | 1,200 | 2,500 | 4,000 |
| Sigil Surge | 500 | 1,200 | 2,500 | 4,000 |
| Sigil Matrix | 400 | 1,200 | 3,000 | 6,000 |
| Runic Lights | 400 | 1,200 | 3,000 | 6,000 |
| Vault Warden | 400 | 1,200 | 3,000 | 6,000 |
| Rune | 300 | 800 | 1,500 | 4,000 |
| Snake | 300 | 800 | 1,500 | 4,000 |

Longer strategy games (Chess, Go) give the most Stormglass. Many challenges also award **prestige ranks** and/or **fishing ranks** at higher difficulties:

| Challenge | Bonus Rewards |
|-----------|---------------|
| Chess | +1-5 PR at all difficulties |
| Go | +1-5 PR at all difficulties |
| Gomoku | +1 PR at Journeyman, +2 PR at Master |
| Shard Fusion | +1 PR at Journeyman, +2 PR at Master |
| Flappy Bird | +1 PR at Journeyman, +2 PR + 1 Fish Rank at Master |
| JezzBall | +1 PR at Journeyman, +2 PR at Master |
| Sigil Surge | +1 PR at Journeyman, +2 PR + 1 Fish Rank at Master |
| Sigil Matrix | +1 PR at Journeyman, +2 PR at Master |
| Runic Lights | +1 PR at Journeyman, +2 PR at Master |
| Vault Warden | +1 PR at Journeyman, +2 PR at Master |
| Minesweeper | +1 PR at Master |
| Snake | +1 PR at Master |
| Rune | +1 Fish Rank at Journeyman, +1 PR + 2 Fish Ranks at Master |
| Morris | +1 Fish Rank at Master |

Check the challenge menu for exact rewards before accepting.

## Discovery Weights

Not all challenges appear with equal frequency. Quick games show up more often, while longer strategy games are rarer:

| Challenge | Relative Frequency |
|-----------|-------------------|
| Rune Deciphering | Most common (~12%) |
| Trap Detection | Very common (~11%) |
| Serpent's Path | Common (~9%) |
| Skyward Gauntlet | Common (~8%) |
| Sigil Surge | Common (~8%) |
| Shard Fusion | Common (~8%) |
| Runic Lights | Common (~8%) |
| Containment Breach | Moderate (~7%) |
| Sigil Matrix | Moderate (~7%) |
| Vault Warden | Moderate (~7%) |
| Gomoku | Occasional (~6%) |
| Nine Men's Morris | Uncommon (~5%) |
| Chess | Rare (~3%) |
| Go | Rarest (~3%) |

## Challenge Details

### Chess
A full chess game against an AI powered by a chess engine. Difficulty controls the AI's playing strength. Select your piece, then select the destination square. Move history is displayed in the side panel.

### Go (Territory Control)
Play Go on a 9x9 board with captures, the ko rule, and territory scoring. The AI uses Monte Carlo Tree Search with 500 to 20,000 simulations depending on difficulty. Pass your turn when you're satisfied with your territory.

### Nine Men's Morris
A classic three-phase board game: place 9 pieces, then slide them, then fly when down to 3. Form "mills" (three in a row) to remove opponent pieces. The AI uses minimax search.

### Gomoku (Five in a Row)
Place stones on a 15x15 grid, aiming to get five in a row horizontally, vertically, or diagonally. The AI uses minimax with increasing depth at higher difficulties (depth 2-5).

### Trap Detection (Minesweeper)
Clear a grid without hitting mines. Numbers indicate adjacent mine counts. Use flags to mark suspected mines. Grid sizes and mine counts increase with difficulty.

### Rune Deciphering
Guess a hidden sequence of colored runes. After each guess, you receive feedback showing which runes are correct (right color, right position) and which are present but misplaced. The number of rune slots increases with difficulty (4-6).

### Serpent's Path (Snake)
Guide your serpent around a 26x26 grid collecting food to grow. Avoid hitting walls or your own tail. At Novice, collect 10 food at 200ms tick speed. At Master, collect 25 food at 90ms -- a serious test of reflexes.

### Skyward Gauntlet (Flappy Bird)
Tap (or press a key) to flap and navigate through gaps in pipes. Gravity pulls you down; each flap boosts you up. Gap sizes shrink with difficulty (7 rows at Novice, 4 at Master). You have 3 lives.

### Containment Breach (JezzBall)
Bouncing balls ricochet around a 34x22 grid. Build horizontal or vertical walls to divide the space and trap the balls. You need to capture a percentage of the area to win (60-84% depending on difficulty). More balls at higher difficulties (2-5). You have 3 lives -- lose one if a ball hits a wall while it's being built.

### Sigil Surge (Runic Shift)
A panel-matching action puzzle on a 6x12 grid. Swap adjacent rune panels to create matches of 3+ same-colored runes. Blocks rise from below on a timer (7000ms at Novice, 3000ms at Master). Create chain combos for bonus points. You lose a life when blocks reach the top. 3 lives, 5 rune colors.

### Sigil Matrix (Sudoku)
Classic Sudoku on a 9x9 grid. Fill the board so every row, column, and 3x3 box contains each of the 9 rune symbols exactly once. Pre-filled cells are immutable; conflicting placements are highlighted. Supports pencil marks to track possibilities. Difficulty controls the number of given cells (38-42 at Novice, 22-24 at Master).

### Shard Fusion
A 2048-style tile-merging puzzle on a 4x4 grid. Slide all tiles in one direction; tiles with matching values merge into one. New tiles spawn after each move. Reach the target value to win: 512 (Novice), 1024 (Apprentice), 2048 (Journeyman), 4096 (Master). You lose when no more moves are possible -- think ahead.

### Runic Lights
A Lights Out puzzle. The grid starts with some runes lit. Toggle a rune to flip it and all its orthogonal neighbors. Your goal is to extinguish every light. Grid size increases with difficulty (3x3 to 6x6), and you have a move limit (3x the par solution depth). Finding the shortest path requires working backwards from the solution.

### Vault Warden
A Sokoban-style puzzle. Navigate a dungeon vault and push crates onto their goal positions. Only pushes are allowed -- you can't pull. Think several moves ahead before committing; a misplaced crate can deadlock the puzzle. You have 5 restart attempts per session (pressing R resets the level). Harder difficulties use larger, more complex vaults.

## Tips

- **Start with puzzles.** Rune Deciphering and Trap Detection are great for learning the challenge system with minimal time investment.
- **Novice is worth it.** Even Novice difficulty grants rewards. Don't skip easy wins.
- **Build the Library.** The Haven Library room increases your challenge discovery rate, giving you more opportunities to play.
- **Forfeiting is safe.** If a challenge is going badly, forfeiting just counts as a loss -- no penalty beyond missing the reward.
- **Action games need a steady hand.** Snake and Skyward Gauntlet at Master difficulty are genuinely hard. Practice at lower difficulties first.

## Related Pages

- [[Stormglass]] -- Challenges are a primary source of Stormglass currency
- [[Haven]] -- Library room boosts challenge discovery
- [[Prestige]] -- Challenges require P1+ and reward prestige ranks
- [[Achievements]] -- Track challenge wins across all game types and difficulties
