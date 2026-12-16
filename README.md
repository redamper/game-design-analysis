# Game Design Analysis — Multi-Domain Agent Skill

A modular, progressive-disclosure agent skill for analyzing, critiquing, balancing, and designing games across all core disciplines, synthesized from the game design canon.

## Canon Sources Synthesized

- **Jesse Schell** — *The Art of Game Design: A Book of Lenses*
- **Raph Koster** — *A Theory of Fun for Game Design*
- **Katie Salen & Eric Zimmerman** — *Rules of Play: Game Design Fundamentals*
- **Tynan Sylvester** — *Designing Games: A Guide to Engineering Experiences*
- **Steve Swink** — *Game Feel: A Game Designer's Guide to Virtual Sensation*
- **George Skaff Elias, Richard Garfield & K. Robert Gutschera** — *Characteristics of Games*
- **Ernest Adams & Joris Dormans** — *Game Mechanics: Advanced Game Design* (Machinations)
- **Christopher W. Totten** — *An Architectural Approach to Level Design*
- **Scott Rogers** — *Level Up! The Guide to Great Video Game Design*
- **Derek Yu** — *Spelunky*
- **Brenda Romero & Ian Schreiber** — *Challenges for Game Designers*
- **Don Norman** — *The Design of Everyday Things*

## Structure

The skill uses **progressive disclosure**: [`SKILL.md`](./SKILL.md) acts as a lightweight orchestrator and routing table, loading only the 1–3 domain manuals needed for a given request:

- [`SKILL.md`](./SKILL.md) — Routing table, canon mental-model map, 5-step audit workflow, cross-domain seam checks, and critique output format
- [`references/01-core-mechanics-and-loops.md`](./references/01-core-mechanics-and-loops.md) — Core loops, Meaningful Play, interesting decisions, elegance/verb compression, combinatorial depth, mastery & heuristics
- [`references/02-game-feel-combat-and-juice.md`](./references/02-game-feel-combat-and-juice.md) — Swink's 3 pillars, latency & ADSR movement envelopes, forgiveness mechanics, combat frame structure, hitstop, impact layering, camera feel
- [`references/03-level-and-spatial-design.md`](./references/03-level-and-spatial-design.md) — Metric standardization, spatial psychology, arena geometry, 4-beat teaching (*Kishōtenketsu*), procedural generation rules
- [`references/04-balance-systems-and-economy.md`](./references/04-balance-systems-and-economy.md) — Machinations resource flows, feedback loops, transitive vs. intransitive balance, eDPS/HTK breakpoints, multiplicative stacking traps, RNG design
- [`references/05-enemy-encounter-and-ai-design.md`](./references/05-enemy-encounter-and-ai-design.md) — Enemy archetype chessboard, telegraphing & reaction windows, attack-token choreography, readable AI, 3-phase boss blueprints
- [`references/06-progression-pacing-and-retention.md`](./references/06-progression-pacing-and-retention.md) — Sawtooth Flow Channel, vertical vs. horizontal progression, roguelite meta-progression, invisible tutorials, SDT motivation
- [`references/07-ux-clarity-narrative-and-player-psychology.md`](./references/07-ux-clarity-narrative-and-player-psychology.md) — Norman's UX principles, 5-tier combat visual hierarchy, VFX clutter budgets, perceived fairness, indirect control, ludonarrative alignment

## Installation

### Project-Scoped (Recommended for Teams)
Clone or add as a git submodule inside your project's `.agents/skills/` directory:

```bash
git clone https://github.com/redamper/game-design-analysis.git .agents/skills/game-design-analysis
# or as a submodule:
git submodule add https://github.com/redamper/game-design-analysis.git .agents/skills/game-design-analysis
```

### Global (All Projects on Your Machine)
Clone into your global skills directory:

```bash
git clone https://github.com/redamper/game-design-analysis.git ~/.gemini/config/skills/game-design-analysis
```

### Updating
Pull latest changes directly inside the skill repo directory:

```bash
git pull origin main
```
