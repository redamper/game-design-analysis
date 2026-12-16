# 04 — Balance, Systems, Economies & Randomness

**Canon Foundation:** Ernest Adams & Joris Dormans (*Game Mechanics: Advanced Game Design* — Machinations), George Skaff Elias, Richard Garfield & K. Robert Gutschera (*Characteristics of Games*), Tynan Sylvester (*Designing Games*), Jesse Schell (*The Art of Game Design*), Katie Salen & Eric Zimmerman (*Rules of Play*).

---

## 1. What "Balance" Actually Means (Stop Chasing Symmetrical Sameness)

Balance does **not** mean "everything has identical DPS or identical win rate in a vacuum."
Balance means:
1. **No single dominant strategy** collapses the decision space.
2. **Every intended playstyle/tool has a meaningful niche** where it shines.
3. **Player skill, adaptation, and build choices matter more than trivial exploits.**
4. **In single-player / PvE games, *perceived* fairness and dramatic tension matter more than sterile mathematical parity.** (Asymmetry is a feature, not a bug—just keep the broken-feeling synergies *earned* and *contextual*.)

---

## 2. Machinations Resource Flow Audit (Adams & Dormans)

Model every resource (HP, Mana, Stamina, Gold, Ammo, Cooldowns, Crafting Materials) as an internal economy using 5 primitives:
- **Sources:** Where resources enter the game (regen, kills, pickups, chests, timed ticks).
- **Pools:** Where resources are stored (HP bar, mana pool, inventory cap).
- **Converters:** Transforming resource A into resource B (mana → damage; gold → upgrades; HP → risk/blood magic).
- **Traders:** Exchange between actors/systems (shops, sacrifice altars, cooldown-for-burst).
- **Drains:** Permanent removal of resources (taking damage, consumables, repair costs, death penalties).

### Economic Health Checks
- **Inflation / Abundance Collapse:** $\text{Source rate} \gg \text{Drain rate}$ → resource becomes meaningless (e.g., player sits at 100% mana or hoards 99 potions). *Fix:* Add caps, meaningful drains, or convert surplus into risk-reward options (overcharge, rerolls, shops).
- **Starvation / Deadlock:** $\text{Drain rate} > \text{Source rate}$ with no recovery path → player soft-locks or resorts to boring passive waiting (waiting 30s between rooms for mana regen). *Fix:* Tie resource recovery to *active engagement* (e.g., melee hits restore mana, kills drop health orbs, aggressive play fuels the loop).
- **Hoarding / "Too Good to Use" Syndrome:** Players save consumables forever because replacement cost is opaque or scarcity feels permanent. *Fix:* Cap charges and refill on rest/room-clear (Estus Flask model), or make pickups expire/auto-convert if capped.

---

## 3. Feedback Loops (Cybernetics — Salen & Zimmerman / Adams & Dormans)

Audit every major system for both loop types:

| Loop Type | Mechanism | Effect | Best Used For | Danger |
| :--- | :--- | :--- | :--- | :--- |
| **Positive Feedback** (Amplifying) | Success grants more power → makes further success easier (e.g., killstreak buffs, snowballing XP/gold) | Drives decisive endings, rewards mastery, creates power-fantasy highs | Short runs, closing out won matches, rewarding risky play | **Snowball / Runaway Leader** (winner decided in first 20% of match; remaining 80% is pointless) |
| **Negative Feedback** (Stabilizing) | Leading creates friction OR falling behind grants catch-up (e.g., bounty on leader, rubber-banding, escalating costs, upkeep) | Preserves tension, enables comebacks, prevents runaway economies | Long campaigns, multiplayer party games, preventing infinite scaling | **Rubber-Band Resentment** (feels like early skill didn't matter; prolonged stalemates) |

**Design Rule:** Pair a **short-term positive loop** (rewarding momentum within a fight) with a **macro negative brake** (diminishing returns, soft caps, escalating costs, or tougher counter-threats) so the game stays exciting without snapping in half.

---

## 4. Mathematical & Structural Balance Frameworks

### A. Transitive vs. Intransitive Relationships
- **Transitive (Linear Power):** $A > B > C$ (e.g., Bronze Sword < Iron Sword < Steel Sword). Good for vertical progression, **terrible** for sidegrade/build variety because lower items become dead weight.
- **Intransitive (Rock–Paper–Scissors / Contextual Counterplay):** $A$ beats $B$, $B$ beats $C$, $C$ beats $A$ (e.g., AoE beats Swarms, Swarms overwhelm Single-Target Snipers, Snipers burst Heavy Tanks, Heavy Tanks shrug off AoE). **Essential** for keeping multiple spells, weapons, or builds viable simultaneously.

### B. Core Combat Math Audit (Normalized Metrics)
Always compute and compare these baseline ratios rather than eyeballing raw stats:
1. **Effective DPS (eDPS):**
   $$\text{eDPS} = \frac{\text{Damage per Cast} \times \text{Hit Count} \times \text{Accuracy/Uptime}}{\max(\text{Cast Time}, \text{Cooldown})}$$
2. **Resource Efficiency (DPM / Damage per Mana or Stamina):**
   - High-eDPS spells should usually have *lower* efficiency or *higher* risk/commitment; sustained bread-and-butter attacks have *higher* efficiency and *lower* burst.
3. **Time-to-Kill (TTK) & Hits-to-Kill (HTK):**
   - Measure in **integer hits**, not abstract HP! (If an enemy has 100 HP, buffing player damage from 35 → 45 changes *nothing*—it is still a 3-hit kill! Breakpoints matter more than percentages.)
   - **Rule of Thumb Benchmarks (Action/ARPG):**
     - Fodder / Swarm: **1–2 hits** (0.3–1.0 s)
     - Standard Trooper: **3–5 hits** (1.5–3.5 s)
     - Elite / Bruiser: **8–15 hits** (5–12 s)
     - Boss: **60–180 s** (long enough to experience all phases twice, short enough to avoid fatigue)
4. **Effective HP (EHP) & Armor Curves:**
   - Avoid linear % damage reduction (`100% - armor`), which scales hyperbolically to invulnerability near 100%.
   - Use asymptotic armor scaling: $\text{Reduction} = \frac{\text{Armor}}{\text{Armor} + K}$, which makes every point of Armor give a linear increase in EHP ($\text{EHP} = \text{HP} \times (1 + \frac{\text{Armor}}{K})$).

### C. Combinatorial & Synergy Math (Preventing Exponential Explosions)
In modular games (spell crafting, roguelite builds, RPG gear):
- **Additive vs. Multiplicative Stacking Trap:**
  - Three +50% **additive** bonuses = $1 + 0.5 + 0.5 + 0.5 = 2.5\times$.
  - Three +50% **multiplicative** bonuses = $1.5^3 = 3.375\times$. Six multiplicative bonuses = $11.4\times$!
  - *Rule:* Keep same-category bonuses **additive**; reserve **multiplicative** scaling for distinct orthogonal axes (e.g., Base Damage × Attack Speed × Crit × Vulnerability), and audit the worst-case product of the highest multipliers in each bucket.
- **Cost-Power Budget:** When combining modular components (e.g., Form + Modifier + Element), ensure powerful force multipliers (like Multicast, Homing, AoE expansion) carry an explicit **counterweight** (higher mana cost, lower per-hit damage scalar, longer cooldown, or narrower spread) so "stack every multiplier" isn't strictly optimal.

---

## 5. Luck vs. Skill & Randomness Design (Elias, Garfield & Gutschera)

Randomness is not inherently bad—it creates replayability, drama, and improvisation. Distinguish the two kinds:

| Kind of RNG | When It Happens | Examples | Player Perception |
| :--- | :--- | :--- | :--- |
| **Input Randomness** | **Before** the player decides | Procedural room layout, shuffled shop offers, enemy wave roll, dealt hand of cards | **Great!** Forces creative tactical adaptation; skill lies in solving the unexpected puzzle |
| **Output Randomness** | **After** the player commits | Random miss chance on aimed shot, 1–100 wild damage roll, random boss instant-kill | **Risky / Frustrating** if high-variance; feels like the game cheated a skilled decision |

### RNG Sanity Rules
- **Prefer Input Randomness over Output Randomness** in skill-based action/tactics games.
- **Keep Output Variance Tight & Mitigable:** Small variance (±10% damage, crit procs with deterministic pity timers/pseudo-random distribution, or player-triggered guaranteed crits like backstabs/shatter combos) feels exciting without ruining planning.
- **Give Mitigation Levers:** Rerolls, banishes, targeted crafting, or risk-tradeoffs convert frustrating RNG into strategic agency.

---

## 6. Diagnostic Checklist & Anti-Patterns

| Anti-Pattern | Symptom | Root Cause | Concrete Fix |
| :--- | :--- | :--- | :--- |
| **Breakpoint Blindness** | "+15% damage" upgrade feels completely unnoticeable | Doesn't cross integer Hits-to-Kill threshold on common enemies | Audit HTK against enemy HP tiers; tune upgrades to shift HTK cleanly (e.g., 4 hits → 3 hits) or add secondary utility |
| **Multiplicative Meltdown** | Late-game builds deal 100x baseline damage, skipping boss phases | Uncapped independent multipliers stacking across slots | Bucket bonuses additively within categories, cap proc recursion/chains, apply diminishing returns or per-hit damage scalars to Multicast |
| **Dead Resource Pool** | Players ignore mana/stamina or wait passively between rooms | Source ≫ Drain (meaningless) OR Drain > Source with passive-only regen (tedious) | Tie resource generation to active combat verbs (hit/parry/kill/pickup) and give high-impact burst sinks |
| **Degenerate / F.O.O. Strategy** | Low-skill cheese tactic (e.g., corner camping, infinite kiting) outperforms skillful play | Reward-to-effort ratio favors safe degenerate loop | Don't just nerf numbers—add a structural counter (flanking enemy, anti-camp hazard, proximity/combo bonus) |
| **False Trade-Offs** | One option has strictly higher eDPS *and* safety than all peers | Missing cost axis (all pros, no cons) | Assign a clear trade-off matrix (Range vs. Damage vs. Mobility vs. Commitment vs. Resource Cost) |
| **Punishing Output RNG** | Players rage-quit over missed hits or hopeless drop droughts | Unmitigated output randomness / pure uniform RNG | Use pseudo-random distribution (PRD) / pity counters, deterministic proc conditions, and input-randomness variety |
