# 05 — Enemy, Encounter, AI & Boss Design

**Canon Foundation:** Scott Rogers (*Level Up!*), Tynan Sylvester (*Designing Games*), Steve Swink (*Game Feel*), Derek Yu (*Spelunky*), Jesse Schell (*The Art of Game Design*).

---

## 1. The Core Purpose of an Enemy

An enemy is **not** a moving HP sponge—an enemy is a **spatial and mechanical question** posed to the player.
Every enemy type must justify its existence by answering:
1. **What specific player verb or habit does it test?** (e.g., dodging, kiting, prioritizing targets, interrupting casts, using AoE, using cover).
2. **What dominant player strategy does it disrupt?** (e.g., flushes campers out of cover, punishes blind melee mashing, cuts off circular kiting).
3. **How does it combine with *other* enemies to create a multi-variable puzzle?**

> **Palette-Swap Test:** If Enemy B is just Enemy A with +50% HP and +30% damage, Enemy B adds zero tactical depth. Change *behavior*, *geometry*, *timing*, or *win condition*—not just numbers.

---

## 2. Enemy Archetype Taxonomy (The Combat Chessboard)

A healthy enemy roster fills complementary roles (like chess pieces) that interact synergistically:

| Archetype | Tactical Job | Player Habit It Tests | Classic Failure Mode |
| :--- | :--- | :--- | :--- |
| **Fodder / Swarm** | Space filler, pressure volume, resource/kill-trigger fuel | Crowd control, AoE, target sweeping, power fantasy | Too tanky (becomes tedious slog instead of juicy fodder) |
| **Rusher / Chaser** | Forces constant repositioning; breaks stationary sniping | Kiting, spacing, stagger/CC, dash timing | Moves faster than player with zero attack windup (unavoidable contact chip damage) |
| **Artillery / Zoner** | Denies floor space via projectiles, mortars, beams, or hazards | Spatial awareness, weaving, target prioritization | Instant hitscan or off-screen firing without clear sightline/telegraph |
| **Tank / Shielder** | Blocks front lines, protects fragile backline, absorbs spam | Flanking, armor-break/CC, piercing/lobbed tools, patience | Immune to everything with no readable weak point or counter-verb |
| **Disruptor / Buffer / Summoner** | Heals, shields, buffs, or spawns allies; forces urgent priority shifts | Target selection, diving backline, interrupt timing | Unclear visual tether showing *who* is buffing *whom* |
| **Heavy / Bruiser** | High-threat centerpiece with telegraphed, lethal combos | Reading tells, dodge i-frames, punish-window discipline | Zero recovery window after attacks (leaves player with no safe turn to counter) |

**Encounter Composition Rule (Doom / Halo Principle):** Combine **2 to 3 complementary archetypes** per encounter so solving Enemy A puts pressure from Enemy B (e.g., a Shielder protects an Artillery unit while Rushers flush the player out of cover). Avoid dumping 6 unrelated archetypes into a room at once—cognitive overload destroys tactical readability.

---

## 3. The Telegraphing & Fairness Contract

Players tolerate extreme difficulty *only* when every hit feels like **their own readable mistake**. Audit every enemy attack across 4 phases:

```text
[ 1. Intent / Cue ] ─▶ [ 2. Windup / Tell ] ─▶ [ 3. Active Strike ] ─▶ [ 4. Recovery / Punish ]
   Audio + posture       Clear visual shape,     Matches exact visual     Vulnerable pause where
   shifts before move    ground decal / flash    hitbox & duration        player cashes in damage
```

### Mandatory Readability Standards
1. **Silhouette & Color Coding:** Players must identify an enemy's role in **< 0.3 s** in peripheral vision via distinct silhouette size, posture, and color accent (never rely on fine texture details or tiny weapon swaps).
2. **Multi-Channel Tells (Visual + Audio):** Pair an unmistakable pose/glow/ground-indicator with a distinct audio cue (especially critical when enemies attack from the edge of the screen or during VFX-heavy fights).
3. **Fair Reaction Windows:**
   - Standard reactable melee/projectile windup: **350 – 650 ms** (exceeds ~240 ms human visual reaction + dodge startup).
   - Heavy / lethal AoE slam or charge: **700 – 1200 ms** with a progressive fill/ring showing the *exact* detonation frame and radius.
   - Instant / < 250 ms attacks are valid **only** if strictly proximity-gated or rhythmically predictable from a prior long tell.
4. **Honest Hitboxes:** Damage area must never exceed the visual telegraph (ideally 5–10% *more forgiving* inside the visual boundary). Active frames should end immediately when the visual swing/explosion dissipates.
5. **Tracking Cutoff:** Homing or rotation tracking on an enemy melee lunge/charge must **lock direction** 150–250 ms *before* the strike fires, otherwise dodging laterally feels rigged ("ice-skating 180° tracking").

---

## 4. Combat Choreography & "Fair" AI

### AI That *Feels* Smart vs. AI That *Is* Optimal
Mathematically optimal AI (all 8 enemies flanking perfectly and attacking on the exact same frame) feels **cheap and unreadable**, not smart. Design AI for *dramatic legibility*:
- **Attack Token / Slot System:** Limit how many enemies can execute an active attack simultaneously (e.g., max 1–2 melee attackers + 1 ranged volley at once) while others circle, taunt, flank, or hold mid-range. Prevents unavoidable dogpiles.
- **Readable State Transitions ("Barks"):** Make enemies visibly and audibly signal state changes (aggro alert, flanking shout, reload/exhaustion, enraged roar). Players perceive reactive signaling as intelligence.
- **Consistent Physics & Rules:** Enemies should obey the world's rules (taking hazard damage, reacting to knockback/status effects, friendly-fire collisions if systemic like *Spelunky*/*Doom*). Enemies that silently ignore player CC or clip through walls break immersion.
- **No Unpunishable Stunlock Loops:** Either give players brief post-hit invulnerability frames (i-frames) or stagger immunity thresholds so two overlapping hits can't 100-to-0 erase the player without agency.

### Encounter Pacing & Wave Structure
- **Escalation Within a Fight:** Wave 1 establishes space/tempo → Wave 2 introduces a disruptor/flanker that invalidates Wave 1's safe spot → Wave 3 culminates with an Elite centerpiece.
- **Arena × Roster Synergy:** Never design an encounter without its arena. Sniper enemies need long sightlines and cover; rushers need multiple approach angles; zoners shine around choke points.

---

## 5. Boss Design Blueprint (Rogers & Souls/ARPG Canon)

A great boss is a **final exam** on the game's core verbs, staged as dramatic theater:

1. **Rule of 3 Phases:**
   - **Phase 1 (Teach):** Introduce 3–4 clean, isolated signature moves with generous punish windows so the player learns each tell.
   - **Phase 2 (Combine & Accelerate ~60–70% HP):** Chain Phase 1 moves into combos, alter the arena (hazards, walls broken, adds), or add a twist to an existing tell.
   - **Phase 3 (Climax ~25–35% HP):** Peak spectacle and tempo; reward mastery of earlier tells with high-risk, high-reward punish windows.
2. **Clear Punish Windows & Turn-Taking:** After a big combo, the boss must expose a reliable recovery window (1.0–2.5 s) so aggressive, skilled players are rewarded instead of poking once every 20 seconds.
3. **Distance-Responsive Movesets:** Give the boss answers for *both* melee hugging (sweep/slam/jump-back) and distant kiting (gap-closer/beam/projectile volley) so neither range trivializes the fight.
4. **Hit-Feedback & Progression Signals:** Even if a boss doesn't flinch on every light hit, show damage through stagger/poise meters, armor cracks, phase transitions, and vocal/VFX reactions so the player feels impact.
5. **Respect Retry Time:** Put checkpoints immediately before bosses and allow skipping intro cutscenes on retry—long runbacks punish experimentation instead of mastery.

---

## 6. Diagnostic Checklist & Anti-Patterns

| Anti-Pattern | Symptom | Root Cause | Concrete Fix |
| :--- | :--- | :--- | :--- |
| **HP Sponge Syndrome** | Fights drag on long after the player has solved the enemy's pattern | High HP without phase shifts, escalating pressure, or new patterns | Cut HP by 25–40% OR introduce a mid-fight state change/armor break/vulnerability loop |
| **Unfair Off-Screen / Instant Hits** | Player feels randomly damaged without seeing why | Windup < 250 ms, missing audio cue, or off-screen enemy firing | Add screen-edge warning indicator + audio cue, enforce $\ge 350\text{ ms}$ windup, gate ranged attacks to on-screen visibility |
| **Dogpile Chaos** | Player gets cornered and instakilled by simultaneous overlapping attacks | No attack token limit; all enemies share identical chase-and-swing AI | Implement an attack token manager, differentiate engagement radii (melee/mid/far), add brief player post-hit i-frames |
| **Kite-to-Win Trivialization** | Walking backwards while shooting defeats every enemy effortlessly | All enemies are pure melee chasers slower than player | Add intercept/flank behaviors, gap-closing lunges, projectiles that lead player velocity, or zoners that cut off retreat paths |
| **Bullet-Sponge Boss with No Turns** | Player runs away for 15 seconds just to land 1 hit | Hyper-aggressive boss combos with near-zero recovery frames | Add deterministic 1.2–2.0 s recovery/exhaustion after signature attacks; reward risky close-range dodges with longer punish windows |
| **Visual Clutter / Invisible Tells** | Player can't distinguish enemy attacks from own spell effects | Same color palette for player & enemy VFX; low-contrast telegraphs | Reserve a strict high-contrast color (e.g., bright crimson/magenta) exclusively for enemy danger telegraphs rendered above player ground VFX |
