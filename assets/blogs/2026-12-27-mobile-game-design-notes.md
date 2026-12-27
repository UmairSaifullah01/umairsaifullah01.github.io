## Mobile game design notes | 27 December 2026

Today's selection looks at three interesting ways to introduce depth without making a mobile game difficult to learn. These are design observations based on public store listings and release records, not hands-on playtests or performance data. Release dates and availability may vary by country.

### 1. Kitty Yarn Jam - matching on a moving track

**25 December · Android · Mankrik · Sort puzzle**

Colorful yarn moves along a winding track. Cats wait on the board, and the player releases an accessible cat into an open slot so that it can collect yarn of its own color.

The important design decision is timing and capacity. The player must choose which cat can be moved, but also whether its color will be useful for the yarn approaching the collection area. A bad decision can occupy a slot that would be needed by another cat.

**What to study**

- Clear previews of the next incoming colors.
- Winding and wrapping effects as the reward for a match.
- A readable waiting area that shows exactly which slots are occupied.

**Prototype idea:** Build a small track with three colors, three collection slots and a fixed yarn sequence. Test whether players can predict which cat to release before introducing blockers or variable speeds.

[Google Play](https://play.google.com/store/apps/details?id=kitty.yarn.jam)

### 2. Save Robots - indirect control of a moving crowd

**26 December · Android · Two Headed Shark · Strategy puzzle**

Robots keep walking and need help navigating obstacles. Players place tools, such as ladders or stoppers, to change their route and guide them to safety.

Unlike a conventional character controller, the core interaction is choosing what to place and when. Once a tool is placed, the outcome can play out across multiple robots. This creates a satisfying sense of prediction when the whole group follows the intended route.

**What to study**

- Communicate the walking direction and the next hazard before a player acts.
- Keep each tool's behavior consistent and easy to recognize.
- Let a solution play out visibly, rather than resolving it instantly.

**Prototype idea:** Create a small rescue board with a fixed walking path, one obstacle and two helper types. Add a short simulation preview or pause-and-plan mode. Measure failed attempts and the number of times players understand why a robot was lost.

[Google Play](https://play.google.com/store/apps/details?id=com.twoheadedshark.savegame)

### 3. Rotate Sort - Balls Spin Jam

**26 December · iOS regional soft launch · BLANKZONET · Puzzle**

Rotating the board rearranges the player's view of colored pixel pieces and opens opportunities to remove matching groups. The interesting element is how a single rotation may reveal a path or set up several clears.

**What to study**

- Make the result of a rotation predictable before committing it.
- Use stable, high-contrast colors so orientation changes never obscure matching information.
- Reward consecutive clears with short, readable feedback.

**Prototype idea:** Create a rotatable board with only four orientations and two colors. Compare a small ghost preview of the new configuration with no preview, and observe which version makes the rule easier to learn.

[App Store (New Zealand)](https://apps.apple.com/nz/app/rotate-sort-balls-spin-jam/id6850119159)

### More releases worth watching

| Game | Date | Design angle |
| --- | --- | --- |
| [Sushi Jam Fever](https://play.google.com/store/apps/details?id=com.emergence.sushifeast) | 26 Dec | Food orders, replenishment and restaurant progression |
| [Squishy Jigsaw with Cats](https://apps.apple.com/us/app/squishy-jigsaw-with-cats/id6846708745) | 27 Dec | Shaped characters as tactile puzzle pieces |
| [Dig Inc.](https://apps.apple.com/us/app/dig-inc/id6850175615) | 26 Dec (soft launch) | One-finger digging and base upgrades |
| [Tangle Away](https://play.google.com/store/apps/details?id=st.ows.line) | 25 Dec | Dependency puzzles drawn as tangled ropes |
| [Mail Sort](https://play.google.com/store/apps/details?gl=id&id=com.karfarol.mailsort) | 26 Dec | Sorting by meaning rather than color |
| [Fashion Streak](https://apps.apple.com/us/app/fashion-streak-rope-sort-jam/id6850505876) | 25 Dec | Rope sorting with wardrobe items |
| [Tick Tock Town](https://apps.apple.com/us/app/tick-tock-town/id6849439509) | 25 Dec | A world that responds to tactile time controls |

### My prototype pick

Kitty Yarn Jam is the strongest starting point for a short mobile puzzle prototype. The combination of a moving supply, a limited staging area and a color-matching goal gives level designers several meaningful variables without adding another gesture.

Start with the basic mechanic. If players can explain why a move works and where they got stuck, then it is worth investing in animation, art and progression.

Sources: [Recent Android puzzle releases](https://lastnewgames.com/and.php?genre=Puzzle&layout=list&page=0&search_type=game), [December mobile launch records](https://softlaunch.games/archive-2026-12.html), and the linked official store listings.
