# 01 — Core Mechanics, Loops & Decision Architecture

**Canon Foundation:** Raph Koster (*A Theory of Fun*), Katie Salen & Eric Zimmerman (*Rules of Play*), Tynan Sylvester (*Designing Games*), Jesse Schell (*The Art of Game Design*), Elias/Garfield/Gutschera (*Characteristics of Games*), Brenda Romero & Ian Schreiber (*Challenges for Game Designers*).

---

## 1. The Core Loop Hierarchy (Micro / Meso / Macro)

Every game runs on nested loops. A weak inner loop cannot be saved by a complex outer loop.

| Loop Scale | Typical Duration | What Happens | Diagnostic Question |
| :--- | :--- | :--- | :--- |
| **Micro (Moment-to-Moment)** | 0.5 – 10 sec | Aim → fire → dodge → reposition; jump → land → collect | Strip away progression and story: is repeating this action 50 times intrinsically satisfying? |
| **Meso (Encounter / Room / Match)** | 30 sec – 15 min | Clear wave/room → manage resources → choose upgrade/route | Does the player's state *meaningfully change* across the encounter, forcing adaptation? |
| **Macro (Run / Campaign / Meta)** | 20 min – 50 hrs | Build crafting, unlocks, story arc, mastery climb | Does the outer loop feed fresh, meaningful dilemmas *back into* the micro/meso loops? |

**Sylvester's Loop Rule:** Every loop must produce a *delta* in emotional tension (anticipation → action → outcome → reflection/re-planning). If the outcome never surprises or changes the next decision, the loop has collapsed into a chore.

---

## 2. Meaningful Play & Interesting Decisions

### Salen & Zimmerman's Dual Test for Meaningful Play
A player action is **meaningful** only when it satisfies *both*:
1. **Discernibility:** The game immediately communicates what happened as a result of the action (visual, audio, numeric, or physical state feedback).
2. **Integration:** The outcome ripples forward and constrains or enables future game states (e.g., spending mana now means you cannot burst the next wave; knocking an enemy back pushes them into a hazard).

*If discernibility fails:* the player feels confused or ignored.
*If integration fails:* the player feels their choices don't matter (cosmetic interactivity).

### Anatomy of an Interesting Decision (Sylvester & Sid Meier)
A decision is **interesting** only when:
- **No strictly dominant option exists** (no single choice is optimal in all situations).
- **Trade-offs are orthogonal, not purely arithmetic** (comparing "+10% damage" vs. "+12% damage" is a math quiz, not a decision; comparing "higher burst with root self-lock" vs. "lower sustained damage while moving" is a real trade-off).
- **Information is partial but readable** (total certainty = solvable puzzle; total blindness = coin flip; readable uncertainty = tactical tension).
- **There is commitment / opportunity cost** (if you can freely undo or do everything simultaneously, there is no real choice).

**False Decisions to Flag:**
- *Obvious choices* (one option dominates 90%+ of contexts).
- *Blind choices* (player lacks data to form a hypothesis before choosing).
- *Illusory choices* (all branches converge to the same mechanical state).
- *Chore choices* (repetitive low-stakes clicks with a single optimal answer, e.g., manually picking up mandatory gold with zero risk).

---

## 3. Elegance, Depth & Emergence

### The Depth-to-Complexity Ratio (Sylvester / Schell)
$$\text{Elegance} = \frac{\text{Emergent Depth (viable strategies, states, synergies)}}{\text{Rule Complexity (rules the player must learn)}}$$

- **High-elegance mechanics** have simple rules that interact across many contexts (*Portal*'s portal gun, *Spelunky*'s rope/bomb/whip, *Chess* knight movement).
- **Verb Compression Audit:** Count the player's core verbs (move, attack, dash, cast, block, interact). Can one verb do *double duty*? (e.g., a dash that also damages, deflects, or traverses gaps; a spell wall that blocks projectiles *and* traps enemies *and* channels lightning).
- **Combinatorial Systems (e.g., Modular Spells, Card Decks, Relics):**
  - Check for **orthogonal axes**: Each component slot should alter a *different* dimension of behavior (e.g., Delivery Form × Behavioral Modifier × Elemental/Status Rule), not just stack three flat multipliers.
  - Check **cross-interaction density**: Out of $N \times M$ combinations, what percentage produce *qualitatively different tactics* rather than just bigger numbers? Target $\ge 60\%$ qualitatively distinct synergies.

---

## 4. Learning, Mastery & Pattern Architecture (Koster)

Koster's core law: **Fun is the brain's reward for learning, chunking, and mastering patterns.**
Games fail along two opposite cliffs:
1. **Noise Cliff (Unlearnable):** Too many simultaneous uncommunicated variables; player cannot build a mental model → frustration/churn.
2. **Exhaustion Cliff (Solved / Grokked):** Player fully masters the pattern and no deeper layer exists → boredom.

### Heuristics & Skill Layers (Elias, Garfield & Gutschera)
Great deep games support a ladder of increasingly sophisticated **heuristics** (rules of thumb):
- **Skill Floor (Entry):** A new player can survive and understand why they succeeded/failed using 1–2 obvious heuristics (e.g., "don't stand in red circles; shoot closest enemy").
- **Mid-Tier Mastery (Tactical):** Player reads short-term synergies, positioning, timing windows, and resource trades.
- **Skill Ceiling (Positional / Strategic):** Player plans multi-step setups, manages risk profiles, exploits edge-case interactions, and plays around unseen threats.

**Diagnostic Check:** Ask *"What does a 100-hour player do fundamentally differently from a 1-hour player besides having better reflexes or bigger stats?"* If the answer is "nothing", the game lacks depth.

---

## 5. Mechanic-First Validation (Romero & Schreiber)

Before blaming art, VFX, or progression for a dull mechanic, apply the **Graybox / Paper Test**:
- Strip away all animations, sound, lore, and particle effects.
- Ask: *Does the raw rule interaction create tension, spatial dilemmas, or surprising emergent moments?*
- If no, polish will only mask the flaw for 10 minutes—fix the underlying rule constraint, cost, or interaction first.

---

## 6. Diagnostic Checklist & Anti-Patterns

| Anti-Pattern | Symptom | Canon Diagnosis | Concrete Lever / Fix |
| :--- | :--- | :--- | :--- |
| **Dominant Strategy (F.O.O. Trap)** | Players spam one ability/build in 80%+ of situations | Lack of orthogonal trade-offs or enemy counters (Elias/Garfield) | Add situational costs, cooldown/positioning constraints, or enemies that explicitly punish that habit |
| **Isolated Mechanics ("Silos")** | Mechanic B never interacts with Mechanic A | Low elegance / poor rule integration (Sylvester) | Create shared resources, shared spatial states (e.g., status combos, physics knockback into traps), or cross-triggers |
| **Verb Bloat** | 12 buttons/systems, half rarely used | High complexity, low depth (Schell) | Cut or merge overlapping verbs; give core verbs contextual secondary uses |
| **Spreadsheet Choices** | Upgrades are just "+5% X vs +6% Y" | Arithmetic optimization, not interesting decision (Sylvester) | Trade raw stats for rule-changers (range vs. pierce, AoE vs. friendly hazard, burst vs. sustain) |
| **Dead Air / Zero Commitment** | Actions feel weightless, spammy, or consequence-free | Missing opportunity cost or integration (Salen & Zimmerman) | Add startup/recovery commitment, ammo/mana tension, or positional vulnerability on use |
| **Premature Grokking** | Game feels repetitive after 15–30 minutes | Pattern space exhausted too early (Koster) | Introduce mechanical twists, combinatoric enemy/environment pairings, or escalating risk-reward rules |
