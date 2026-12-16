# 06 — Progression, Difficulty Curves, Onboarding & Pacing

**Canon Foundation:** Raph Koster (*A Theory of Fun*), Tynan Sylvester (*Designing Games*), Jesse Schell (*The Art of Game Design*), Derek Yu (*Spelunky*), George Skaff Elias, Richard Garfield & K. Robert Gutschera (*Characteristics of Games*).

---

## 1. The Flow Channel & Difficulty Oscillations (Schell / Csikszentmihalyi / Koster)

Players stay engaged when **Challenge** tracks closely with rising **Player Skill**:
- **Challenge $\gg$ Skill** → Anxiety / Frustration / Rage-quit.
- **Challenge $\ll$ Skill** → Boredom / Autopilot / Churn.

### The Sawtooth Curve (Never a Flat Ramp)
Real flow is **not** a smooth straight diagonal line—it is a **sawtooth oscillation**:
1. **Push** the player briefly toward the upper edge of the channel (tense spike, new enemy combo, boss).
2. **Release** into a brief lower-challenge valley (victory loot, new unlock, breather room, power spike where the player obliterates previously hard enemies to *feel* their growth).
3. **Elevate** the baseline and introduce the next twist.

### Voluntary Risk-Reward & Dynamic Challenge (Yu / Sylvester)
Prefer **player-opted risk** over invisible rubber-banding whenever possible:
- Let skilled players choose harder optional challenges for greater rewards (cursed chests, optional elites, speed timers like *Spelunky*'s Ghost, heat/ascension modifiers, aggressive shop robbing).
- If using invisible Dynamic Difficulty Adjustment (DDA), cap it subtly (e.g., ammo/health drop luck near low HP) so players never feel patronized or cheated out of earned mastery.

---

## 2. Progression Architecture (Vertical vs. Horizontal)

Audit every progression system (XP, unlocks, gear, spell parts, skill trees, roguelite meta) across two axes:

| Axis | What It Changes | Strengths | Trap / Failure Mode |
| :--- | :--- | :--- | :--- |
| **Vertical Progression** (Numbers Up) | +HP, +Damage, +Armor, higher tier stats | Clear tangible growth, smooths difficulty walls for less-skilled players | **Power Creep / Treadmill:** If enemy numbers scale identically with player numbers, gameplay never changes; if player outscales enemies, core combat mechanics become irrelevant |
| **Horizontal Progression** (Options Wide) | New verbs, new spell forms/modifiers, new tactical tools, sidegrades | Expands decision space, keeps Koster's pattern-learning alive, drives replayability | **Choice Overload / Dilution:** Dumping 30 unlocks at once or diluting good synergies in a random pool ruins build identity |

### Healthy Progression Ratios
- **Early Game (First 15–30 min):** Front-load **horizontal** toys that visibly transform how the micro-loop feels (e.g., new movement tech, new spell form, first exciting synergy).
- **Mid Game:** Alternate horizontal tools (new combos/rules) with **meaningful vertical breakpoints** (crossing Hits-to-Kill thresholds) and tougher tactical puzzles.
- **Late / Endgame:** Shift focus from raw stat inflation to **systemic remixing** (mutators, build constraints, multi-archetype gauntlets, mastery scoring).

### Roguelite Meta-Progression Pitfall Audit
- **Bad Meta-Progression:** Mandatory grind where Run 1 is mathematically unwinnable until you farm +200% HP/Damage across 15 dull runs.
- **Great Meta-Progression (*Hades*, *Slay the Spire*, *Spelunky*):**
  1. Skilled players *can* win early (skill remains king).
  2. Meta primarily unlocks **new horizontal variety** (weapons, spell parts, rooms, events) and **agency tools** (rerolls, starting loadouts, shortcuts).
  3. Any vertical meta power has a **low ceiling** and is paired with optional escalating difficulty tiers so endgame stays razor-sharp.

---

## 3. Onboarding & Invisible Tutorials (Schell / Norman / Nintendo Method)

Players do not want to read manuals—they want to **act, observe, and infer**.

### The Onboarding Hierarchy (Best → Worst)
1. **Environmental / Spatial Teaching (Best):** Place an unavoidable safe obstacle that can *only* be passed using the new verb (e.g., a low wall before a jump, a destructible crate blocking the path before a projectile spell).
2. **Contextual Micro-Prompt:** Single diegetic icon/key glyph anchored near the avatar or object at the *exact moment* the verb is needed, disappearing immediately once used.
3. **Interactive Safe Test Room:** Brief sandbox/arena with zero-threat dummy or slow solo enemy to test a new spell/weapon combination freely.
4. **Modal Text Popups / Wall-of-Text Tutorials (Worst):** Interrupts flow, triggers cognitive dismissal ("click OK without reading"), and fails to build muscle memory.

### Pacing First-Time User Experience (FTUE)
- **30-Second Hook:** The player should perform the core fun verb within 30 seconds of pressing Start.
- **One Concept at a Time:** Never introduce 3 simultaneous systems (e.g., crafting + parry + elemental combos) in the same room. Enforce a **Learn → Practice → Confirm** loop before introducing the next mechanic.
- **Progressive Disclosure:** Hide advanced stats, secondary UI tabs, and complex modifiers until the player has demonstrated comfort with the baseline loop.

---

## 4. Motivation, Reward Schedules & Retention (SDT + Sylvester)

Audit whether the game runs on **Intrinsic Motivation** or fragile **Extrinsic Skinner Boxes**:

### Self-Determination Theory (SDT) Triad
1. **Competence:** Does the player clearly feel themselves getting *better* (not just seeing a bigger XP number)?
2. **Autonomy:** Does the player have genuine ownership over *how* they solve problems (build expression, route choice, playstyle freedom)?
3. **Relatedness / Meaning:** Does the world, characters, community, or narrative acknowledge their choices and victories?

### Reward Cadence Checks
- **Short-Term Micro Rewards (every 5–30 s):** Juicy kills, combo chimes, pickups, resource refills.
- **Mid-Term Meso Rewards (every 2–10 min):** Clearing a room/wave, unlocking a new spell part/item, discovering a secret or synergy.
- **Long-Term Macro Goals (every 20–60+ min):** Defeating a boss, completing a build archetype, unlocking a new biome or ending.
- **Push-Your-Luck Loops (*Spelunky* Principle):** Give players a visible, tempting prize right next to escalating danger (e.g., stay for a bonus wave or grab extra loot while time/HP ticks down) so greed—not unfair RNG—causes memorable deaths.

---

## 5. Diagnostic Checklist & Anti-Patterns

| Anti-Pattern | Symptom | Root Cause | Concrete Fix |
| :--- | :--- | :--- | :--- |
| **Tutorial Text Wall** | Players skip text, then immediately ask "how do I do X?" | Front-loaded passive reading instead of active spatial discovery | Cut modal walls; design a 60-second playable intro sequence with 1 mechanic per beat and live contextual button prompts |
| **Difficulty Cliff / Wall** | 70% of players quit at Stage 2 or Boss 1 | Unannounced leap in required skill/DPS without teaching intermediate heuristics | Add a mini-encounter teaching the boss's core mechanic beforehand, smooth the HP/damage ramp, or provide an optional power-up side route |
| **Empty Stat Treadmill** | Leveling up feels obligatory and boring | Pure vertical scaling (+5% stats while enemies get +5% HP) with zero gameplay change | Replace flat stat bumps with rule-bending perks, new verbs, or visibly distinct gameplay breakpoints |
| **Mid-Game Sag** | First 15 minutes are fun, then hours 2–4 drag | Core patterns grokked; no new mechanical twists, enemy pairings, or build transformations | Introduce a mid-game mechanical twist, unlock a second combinatorial layer, or shift biome spatial grammar |
| **Punishing Death Loop** | Losing feels demotivating instead of "one more run!" | Long restart friction, slow early game with no choices, or opaque reason for death | Cut restart time to < 3 seconds, give an exciting early choice in Room 1, and clearly show *what* killed the player |
| **Pool Dilution** | Unlocking more content makes runs feel *worse* | Adding niche items to a single flat RNG pool lowers synergy consistency | Group drops by theme/synergy tags, offer 3-choice drafts instead of 1 random drop, or give reroll/banish agency |
