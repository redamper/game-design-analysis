# 07 — UX Clarity, Readability, Player Psychology & Narrative Alignment

**Canon Foundation:** Don Norman (*The Design of Everyday Things*), Jesse Schell (*The Art of Game Design*), Tynan Sylvester (*Designing Games*), Katie Salen & Eric Zimmerman (*Rules of Play*).

---

## 1. Norman's Six UX Principles Applied to Games

Every confusion bug in a game is either a **Gulf of Execution** (*"How do I do what I intend?"*) or a **Gulf of Evaluation** (*"What just happened, and did it work?"*). Audit both gulfs using Norman's 6 lenses:

| Principle | Game Design Meaning | Diagnostic Test |
| :--- | :--- | :--- |
| **Affordances** | What actions an object/space physically allows (walkable ground, climbable ledge, breakable crate) | Can a player tell what is interactive *without* hovering a cursor or reading a tooltip? |
| **Signifiers** | Explicit visual/audio cues signaling *where* and *how* to act (cracks on breakable walls, glowing pickup halos, pulsing buttons) | Are interactive elements clearly distinguished from decorative background art? |
| **Conceptual Model** | The player's mental simulation of how the game's rules work (e.g., "Fire burns over time; Frost slows; Lightning chains") | Does the mechanic behave consistently with player intuition—or does it contain hidden, arbitrary exceptions? |
| **Mapping** | Spatial/logical alignment between controls/UI and in-world effect (e.g., left-to-right slots match 1-2-3 hotkeys; directional aim matches cursor) | Do controls, menus, and HUD positions map naturally without requiring memorization? |
| **Feedback** | Immediate, unambiguous confirmation of every input, blocked action, cooldown, or state change | When an action *fails* (out of mana, on cooldown, out of range), does the game clearly tell the player *why* (error click + brief bar pulse) instead of silent failure? |
| **Constraints** | Physical, logical, or visual guardrails that prevent invalid/accidental mistakes (greying out unslottable parts, locking cursor, confirming destructive actions) | Does the UI prevent silly errors naturally rather than blaming the player afterward? |

---

## 2. Visual Hierarchy & Signal-to-Noise Ratio (Critical for Action/ARPGs)

When combat gets intense, human visual bandwidth saturates quickly. Enforce a strict **5-Tier Visual Priority Stack** (highest contrast/saturation at the top):

1. **Tier 1 (Highest Priority — Instant Survival):** Enemy danger telegraphs, incoming lethal projectiles, player avatar silhouette & hurtbox.
2. **Tier 2 (Immediate Tactics):** Active enemies, active status icons (stun/burn/slow), player attacks & active hitboxes.
3. **Tier 3 (Interactive Affordances):** Pickups, levers, cover boundaries, hazards, destructibles.
4. **Tier 4 (HUD / Spatial UI):** Health/mana bars, cooldown readiness, floating damage/crit numbers.
5. **Tier 5 (Lowest Priority — Grounding Context):** Floor textures, background props, ambient particles, atmospheric lighting.

### Readability Rules
- **Value & Saturation Discipline:** Keep floors and backgrounds **desaturated and lower-contrast** (mid-dark or mid-light values) so high-saturation characters, spells, and enemy tells pop effortlessly (Figure-Ground Separation).
- **Color Semantics Consistency:** Pick a strict color language and never break it (e.g., Red/Crimson = enemy danger; Green/Gold = healing/loot; Cyan/Blue = mana/frost; White/Yellow = crits/interactables).
- **VFX Clutter Budget:** Big spells and combos (e.g., Multicast + AoE + Trails) must scale **opacity down** or hug the ground plane when overlapping, so player fireworks never blind the player to an enemy windup underneath.
- **Peripheral Vision HUD:** During active combat, players' eyes stay locked on the **center 40% of the screen** (avatar + immediate threats). Put urgent state cues *near the avatar* (diegetic glow, cursor ring, audio chime on cooldown ready, screen-edge vignette on low HP)—never bury urgent combat info solely in extreme screen corners.

---

## 3. Player Psychology & Fairness Perception (Sylvester / Schell)

Players do not experience your code—they experience their **psychological interpretation** of your code.

- **Perceived Fairness > Mathematical Fairness:**
  - True 50/50 RNG streaks (4 misses in a row) *feel* rigged; biased pseudo-random distribution (PRD) feels fair.
  - Giving the player 1 HP "last-stand grace" (surviving a lethal hit at 1 HP once per fight on a hidden cooldown) feels thrilling and fair.
  - Showing *exact* cause of death or damage source prevents "that was bullshit" resentment.
- **Loss Aversion (Kahneman & Tversky via Sylvester):** Losing something you already hold hurts roughly **2× as much** as gaining the equivalent feels good. Frame negative mechanics as *missed bonuses* or *voluntary trade-offs* whenever possible (classic *WoW* Rested XP framing).
- **Anchoring & Contrast:** Players judge a weapon/spell's power against the *first* thing they used and the *last* thing they used. Make the starter kit crisp and reliable, then let new unlocks contrast boldly in silhouette, tempo, and sound.
- **The Zeigarnik Effect (Open Loops):** Showing the player a locked door, a teased boss silhouette, a partially filled spellbook grid, or an almost-complete combo creates powerful intrinsic pull to keep playing.
- **Indirect Control (Schell):** Rather than forcing behavior with invisible walls or nag popups, steer players subtly through **Goals, Constraints, Interface, Visual Design, Characters, and Music** so they feel like every choice was their own idea.

---

## 4. Narrative-Mechanic Alignment (Elemental Tetrad)

Schell's **Elemental Tetrad** demands that **Mechanics, Story/Fantasy, Aesthetics, and Technology** all point in the same direction:

- **Ludonarrative Harmony:** The mechanics *embody* the fantasy. (e.g., if the fantasy is "experimental arcane spellcrafter", mixing modular parts mid-run and watching visuals/audio/physics dynamically morph *is* the story).
- **Ludonarrative Dissonance (Red Flag):** When the fantasy promises one emotion and the mechanics force the opposite (e.g., an "unstoppable god of thunder" who has to hide behind crates for 10 seconds waiting for mana regen, or a "stealthy assassin" forced into mandatory 50-enemy horde waves).
- **Environmental & Emergent Storytelling:**
  - *Authored Environmental Storytelling:* Arena props, scorch marks, broken pillars, and pickup placement tell history silently without stopping gameplay.
  - *Emergent Narrative (Sylvester — RimWorld / Yu — Spelunky):* Memorable "watercooler stories" arise when overlapping systemic rules collide unexpectedly ("I built a wall to block the archer, then chained lightning off my own summon to wipe the ambush at 2 HP"). Maximize **systemic legibility** so players understand *why* the crazy chain reaction happened and can retell it.

---

## 5. Diagnostic Checklist & Anti-Patterns

| Anti-Pattern | Symptom | Root Cause | Concrete Fix |
| :--- | :--- | :--- | :--- |
| **Visual Noise / Camouflaged Danger** | Players die to hazards or enemies "they never saw" | High-contrast busy floor textures; enemy/player VFX share identical hues | Desaturate/darken floor values, add high-contrast outlines or ground silhouettes to enemies, reserve one unmistakable hue for enemy danger |
| **Silent Failure** | Player mashes a button during cooldown/low mana and thinks input is broken | Missing negative feedback (Gulf of Evaluation failure) | Add crisp distinct "denied" audio tick + brief red/amber flash on mana bar or near cursor |
| **Corner-Locked Combat Info** | Players constantly die with full potions or unused cooldowns | Urgent info lives only in tiny HUD corners far from gaze focus | Add subtle diegetic/near-avatar cues (audio chime when cooldown finishes, subtle cursor arc or avatar glow, low-HP vignette + heartbeat) |
| **Tooltip Soup / Hidden Math** | Players don't understand what stats or items actually do | Vague flavor-only descriptions OR opaque walls of raw formulas | Layer tooltips: 1-line punchy plain-English rule ("Fires 3 bolts in a cone; -25% damage per bolt") + optional detailed numbers |
| **Broken Conceptual Model** | Players expect interaction X (e.g., fire melts ice / wall blocks beams) and nothing happens | Thematic expectations contradict mechanical implementation | Either implement the intuitive systemic interaction OR change the visual/theme signifier so it doesn't promise a rule that doesn't exist |
| **Ludonarrative Dissonance** | Game feels tonally confused despite good individual pieces | Mechanics incentivize behavior that contradicts stated fantasy/pillars | Re-align either the mechanical incentive (reward fantasy-aligned play) or the aesthetic framing so both reinforce the same Essential Experience |
