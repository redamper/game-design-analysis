---
name: game-design-analysis
description: >-
  Multi-domain game design analysis, critique, and blueprint skill synthesized from
  the game design canon (Schell, Koster, Salen & Zimmerman, Sylvester, Swink,
  Elias/Garfield/Gutschera, Adams & Dormans, Totten, Rogers, Yu, Romero & Schreiber,
  Norman). Use whenever the user asks to analyze, critique, diagnose, balance, or
  design any aspect of a game—including core mechanics and loops, game feel and
  combat, level and spatial design, balance and economies, enemy and encounter
  design, progression and pacing, procedural generation, or UX clarity and player
  psychology—whether for a concept, design doc, or an existing codebase/project.
---

# Game Design Analysis (Canon Multi-Domain Framework)

A rigorous, multi-domain framework for analyzing, diagnosing, and improving any aspect of a game. Grounded in the core game design canon, this skill separates **player experience goals** from **underlying mechanical, spatial, mathematical, and perceptual levers**, and avoids vague feedback ("make it more fun", "tweak numbers") in favor of concrete, testable diagnoses.

---

## Progressive Disclosure: Domain Routing Table

Do **not** load every reference file at once. Identify which domain(s) the user's question touches (usually 1–3) and read **only** those files from `./references/`:

| If the task involves... | Read this reference | Primary Canon Lenses |
| :--- | :--- | :--- |
| Core loop, verbs, decision depth, elegance, emergence, synergies, skill ceiling, fun/mastery | [01-core-mechanics-and-loops.md](./references/01-core-mechanics-and-loops.md) | Koster, Salen & Zimmerman, Sylvester, Schell, Elias/Garfield, Romero & Schreiber |
| Controls, responsiveness, hitstop, combat timing, kinesthetics, camera, "juice", animation feel | [02-game-feel-combat-and-juice.md](./references/02-game-feel-combat-and-juice.md) | Swink, Rogers, Norman, Yu, Schell |
| Level layout, flow, sightlines, landmarks, pacing beats, metrics, arenas, procedural generation | [03-level-and-spatial-design.md](./references/03-level-and-spatial-design.md) | Totten, Rogers, Yu, Norman, Schell |
| Balancing, DPS/TTK, resource loops, economies, dominant strategies, RNG/luck, scaling curves | [04-balance-systems-and-economy.md](./references/04-balance-systems-and-economy.md) | Adams & Dormans (Machinations), Elias/Garfield, Sylvester, Salen & Zimmerman |
| Enemy archetypes, roles, telegraphing, encounter choreography, AI readability, boss design | [05-enemy-encounter-and-ai-design.md](./references/05-enemy-encounter-and-ai-design.md) | Rogers, Sylvester, Swink, Yu, Schell |
| Difficulty curves, flow channel, onboarding/tutorials, unlocks, roguelite runs, retention/pacing | [06-progression-pacing-and-retention.md](./references/06-progression-pacing-and-retention.md) | Koster, Sylvester, Schell, Yu, Elias/Garfield |
| Readability, VFX clutter, affordances, HUD/diegetic UI, fairness perception, narrative-mechanic fit | [07-ux-clarity-narrative-and-player-psychology.md](./references/07-ux-clarity-narrative-and-player-psychology.md) | Norman, Schell, Sylvester, Salen & Zimmerman |

For a **full-game audit** (e.g., "review my whole game"), run a triage pass across all 7 domains, prioritize the 2–3 highest-leverage bottlenecks first, and load their references deeply rather than giving shallow surface notes on everything.

---

## Canon Synthesis: Mental Model Map

Each canon work contributes a distinct analytical weapon. Match the lens to the problem:

- **Jesse Schell (*The Art of Game Design*)** → *Elemental Tetrad* (Mechanics, Story, Aesthetics, Technology must reinforce one another), *Essential Experience*, *Indirect Control*, and multi-perspective *Lenses*.
- **Raph Koster (*A Theory of Fun*)** → Fun = learning and mastering patterns (*grokking*). Games die when patterns become trivial (boredom) or illegible (noise).
- **Katie Salen & Eric Zimmerman (*Rules of Play*)** → *Meaningful Play* requires **Discernibility** (immediate feedback on action) + **Integration** (actions alter future game state). Formal systems, emergence, cybernetic feedback.
- **Tynan Sylvester (*Designing Games*)** → Mechanics are *engines of emotion*. Focus on elegance (depth ÷ complexity), non-trivial trade-offs, experiential loops, and ruthless iteration against player reality.
- **Steve Swink (*Game Feel*)** → Virtual sensation = **Real-Time Control** + **Simulated Space** + **Polish**. Measure latency, response curves, anticipation/impact/recovery, and kinesthetic coherence.
- **George Skaff Elias, Richard Garfield, K. Robert Gutschera (*Characteristics of Games*)** → Structural traits: luck vs. skill, positional vs. tactical heuristics, downtime, metagame health, and multiplayer/asymmetric dynamics.
- **Ernest Adams & Joris Dormans (*Game Mechanics: Advanced Game Design*)** → *Machinations* resource graphs (Sources, Drains, Converters, Pools, Traders), positive/negative feedback loops, and emergent economy stability.
- **Christopher W. Totten (*An Architectural Approach to Level Design*)** → Spatial psychology: prospect & refuge, landmarks, sightlines, negative space, pacing via enclosure/release, and metric-driven architecture.
- **Scott Rogers (*Level Up!*)** → Practical combat, enemy roles, camera rules, beat charts, 3-phase bosses, and the "Rule of 3" for teaching mechanics.
- **Derek Yu (*Spelunky*)** → Tight risk-reward loops, readable procedural generation (critical path + hand-crafted chunks), interlocking systemic hazards, and scope discipline.
- **Brenda Romero & Ian Schreiber (*Challenges for Game Designers*)** → Mechanic-first prototyping (strip away presentation—does the core rule set still produce tension on paper?).
- **Don Norman (*The Design of Everyday Things*)** → Affordances, signifiers, conceptual models, natural mapping, constraints, and closing the **Gulf of Execution** and **Gulf of Evaluation**.

---

## Standard 5-Step Analysis Workflow

Follow this procedure whenever analyzing a game, feature, system, or design proposal:

### Step 1: Anchor the Design Intent
Before judging anything, state (or ask if ambiguous):
1. **Target Essential Experience (Schell / MDA):** What specific emotions, fantasies, or cognitive states should the player feel? (e.g., "tactical improvisation under pressure", "methodical mastery", "chaotic power fantasy").
2. **Genre & Player Contract:** What expectations come with the genre (e.g., ARPG, platformer, roguelite, tactics)? Never critique a twitch action game for lacking spreadsheet depth, or a strategy game for lacking hitstop.
3. **Core Pillars (max 3–4):** Every element must serve at least one pillar; anything that fights a pillar is bloat or friction.

### Step 2: Inspect Ground Truth (When Analyzing a Real Project)
If the user is asking about a game in the active workspace:
- **Inspect actual implementation data** before theorizing: ScriptableObjects, tuning constants, cooldowns, speeds, HP/damage formulas, hitbox sizes, enemy AI state machines, scene layouts, spawn tables, and animation/VFX timings.
- Do **not** assume how a mechanic works from its name alone—verify the real numbers and state transitions.
- Quote specific values and files when diagnosing issues.

### Step 3: Load & Apply Domain Modules
- Read the 1–3 relevant files in `./references/`.
- Evaluate the design systematically against each module's **Diagnostic Criteria**, **Metrics/Heuristics**, and **Anti-Patterns**.
- Explicitly separate **Symptoms** (e.g., "combat feels spammy") from **Root Causes** (e.g., "zero recovery commitment + infinite mana regen + enemies lack punish windows or flanking pressure").

### Step 4: Run Cross-Domain Seam Checks
Most fatal design flaws hide at the **intersections** between domains. Always check these 6 seams:
1. **Mechanics × Level Geometry:** Do arena sizes, cover, sightlines, and choke points match weapon ranges, movement speeds, and AoE radii?
2. **Mechanics × Enemy Design:** Does each enemy force the player to use a *different* mechanic/verb, or can one dominant tactic solve every encounter?
3. **Game Feel × Clarity (UX):** Does juice (screenshake, particles, hitstop) *enhance* readability, or does it obscure enemy telegraphs and hitboxes?
4. **Balance × Progression:** Does vertical stat scaling trivialize earlier mechanics or break core combat timing (e.g., one-shotting skips telegraph/dodge loops)?
5. **Economy × Pacing:** Do resource drains and replenishments create tense peaks and valleys, or permanent scarcity/abundance flatlines?
6. **Randomness × Agency:** Does RNG create fresh tactical puzzles (*input randomness* before the player decides) or invalidate skilled choices (*output randomness* after)?

### Step 5: Deliver an Actionable Blueprint
Structure every analysis using the output format below so the designer can immediately act and playtest.

---

## Standard Output Format

Adapt depth to the user's request (concise for a single mechanic, structured report for a full system audit), but preserve these elements:

1. **Design Intent & Core Loop Snapshot:** 2–3 lines locking in what the feature/game is trying to achieve.
2. **What Works (Strengths to Protect):** Identify load-bearing strengths so fixes don't accidentally break what's already good.
3. **Diagnosed Issues (Prioritized by Severity: Critical / High / Medium):**
   - For each issue: **Symptom** → **Root Cause (Canon Lens)** → **Evidence** (numbers, interactions, or structural logic) → **Concrete Fix** (specific lever + trade-off).
4. **Cross-Domain Ripple Check:** Note any secondary effects a proposed change will trigger in adjacent domains (e.g., "increasing player dash speed by 25% will require widening arena choke points or adding tracking/lead to ranged enemies").
5. **Playtest Verification Hypothesis:** 2–4 observable player behaviors to watch for after making the change (e.g., "Players should stop kiting in one circle and start weaving between cover during enemy volley windups").

---

## Anti-Patterns for the Analyst (Never Do These)

- **No Generic Platitudes:** Never say "add more variety", "polish the feel", or "balance the numbers" without specifying *what* axis of variety, *which* frame/curve parameter, or *what* mathematical relationship is broken.
- **No Complexity Creep:** Never recommend adding a brand-new subsystem if tuning, constraining, or cross-linking existing mechanics solves the problem (Sylvester's elegance principle).
- **No Taste-Imposing:** Critique against the game's *own* stated pillars and player contract, not personal genre preferences.
- **Always State Trade-Offs:** Every design lever has a cost (e.g., tighter hitboxes increase skill expression but raise frustration on near-misses; stronger telegraphing increases fairness but lowers chaotic horror). Call the trade-off out explicitly.
