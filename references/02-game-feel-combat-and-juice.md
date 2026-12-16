# 02 — Game Feel, Combat Kinesthetics & Juice

**Canon Foundation:** Steve Swink (*Game Feel*), Scott Rogers (*Level Up!*), Don Norman (*The Design of Everyday Things*), Derek Yu (*Spelunky*), Jesse Schell (*The Art of Game Design*).

---

## 1. Swink's Three Pillars of Game Feel

"Game feel" is the tactile, kinesthetic illusion of interacting with a physical world in real time. It requires **all three** pillars working in harmony:

1. **Real-Time Control:** Continuous, immediate, low-latency translation of player intent into avatar motion/action.
2. **Simulated Space:** Collision, momentum, friction, gravity, knockback, and object interaction that behave with consistent physical logic.
3. **Polish ("Juice"):** Audiovisual and micro-temporal exaggeration (hitstop, recoil, sparks, pitch-shifted SFX, animation squash/stretch) that *sells* physical mass and impact without altering the core simulation unfairly.

> **Critical Rule:** Polish amplifies underlying control and space—it cannot fix floaty movement, sluggish input latency, or broken hitboxes. Always audit Pillars 1 and 2 before tuning Pillar 3.

---

## 2. Quantitative Feel Benchmarks & Envelopes

Inspect actual numbers in code/config against human perceptual thresholds (Swink):

### Perceptual Latency Thresholds
- **< 50 ms:** Feels instantaneous and razor-sharp.
- **50 – 100 ms:** Acceptable for deliberate/heavy actions; noticeable if unexpected on movement/dodge.
- **> 100 ms (without intentional windup animation):** Feels "sluggish", "sticky", or "broken".
- **Correction Window (~240 ms):** Average human visual reaction time. An enemy attack with < 250 ms total telegraph is *unreactable* on sight alone (requires prediction/spacing instead of reaction).

### Movement ADSR Envelope (Attack – Decay – Sustain – Release)
Audit every movement controller (walk, sprint, dash, jump, turn) across 4 phases:
1. **Attack (Acceleration to top speed):**
   - Snappy action/ARPG/platformer: **0.05 – 0.15 s** (nearly instant response).
   - Weighty/vehicle/realistic: **0.25 – 0.6 s**.
2. **Sustain (Top speed):** Must match arena scale and projectile speeds (player should cross their own screen viewport in roughly **2.5 – 4.5 s** in top-down action/ARPGs).
3. **Release (Deceleration / Friction):**
   - High friction (**0.05 – 0.12 s** to stop) = crisp precision (Celeste, Hades).
   - Low friction = slippery/icy feel; dangerous near pits or tight bullet-hell patterns.
4. **Direction Reversal (Turnaround / Skidding):** Grant higher acceleration when reversing direction than when starting from standstill so dodging feels responsive.

### Forgiveness Mechanics ("Invisible Helpers")
Players judge feel by *intent*, not pixel-perfect frame logic. Check for:
- **Input Buffering (80 – 150 ms):** Pressing attack/dash/jump slightly *before* the previous recovery/landing finishes queues the action cleanly instead of dropping the input.
- **Coyote Time (80 – 130 ms):** Allowing jump/dash briefly after leaving a ledge (platformers) or forgiving slight edge clips on dodge frames.
- **Hurtbox vs. Hitbox Asymmetry (Favor the Player):**
  - *Player attacks:* Generous hitbox (slightly larger than visual blade/bolt).
  - *Player hurtbox:* Slightly *smaller* than visual body (especially in bullet-hell/top-down ARPGs) so near-misses feel heroic rather than cheap.
- **Aim Assist / Magnetization (Soft):** Subtle projectile magnetism or cone-snap on melee swings prevents frustrating 1-pixel misses while preserving skill.

---

## 3. Combat Frame Architecture (Anticipation – Active – Recovery)

Every attack, spell, or dodge is a 3-phase rhythmic contract (Rogers & Swink):

```text
[ Anticipation / Windup ] ──▶ [ Active / Impact ] ──▶ [ Follow-Through / Recovery ]
   Communicates intent &        Hitbox live, hitstop,      Commitment cost &
   weight; sets timing          VFX/SFX burst, recoil      cancel window timing
```

### Tuning Levers by Feel Archetype
| Archetype | Windup | Active | Recovery | Cancel Rules | Emotional Feel |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Snappy / Fast (Hades, Dead Cells)** | Very short (30–100 ms) | Brief | Short, **dash-cancelable** | Dash cancels recovery immediately | Fluid, aggressive, empowering |
| **Deliberate / Heavy (Souls, Monster Hunter)** | Long (250–600 ms) | Medium | Long, **locked** | No early cancel; buffered queue only | Weighty, tense, high commitment |
| **Spellcaster / ARPG Hybrid** | Short-medium (100–250 ms) | Projectile/AoE spawn | Short-medium; scales with Cast Speed | Movement or dash cancels tail frames | Rhythmic, kiting-friendly, punchy |

### Hitstop (Freeze Frames / Impact Pause)
Briefly pausing attacker + target animation/velocity on contact sells mass better than almost any other technique:
- **Light hit / rapid projectile:** 0 – 25 ms (or micro-flash + recoil only; avoid freezing the whole world on rapid DoTs/beams!).
- **Medium melee / heavy spell impact:** 35 – 70 ms.
- **Heavy finisher / critical / kill blow:** 80 – 140 ms.
- **Warning:** In multiplayer or bullet-hell games, apply hitstop *locally* to the hit entity's animator/shake rather than global `Time.timeScale = 0`, or rapid hits will stutter player movement!

---

## 4. Sensory Cohesion & Impact Layering ("Juice")

A single hit should stack **4 synchronized micro-signals** within 1–2 frames of impact:
1. **Visual Flash & Silhouette Pop:** 1–3 frames of white/high-emission hit-flash on the target + directional spark/debris burst away from hit normal.
2. **Physical Displacement:** Micro-knockback, target squash/stretch, or caster recoil (proves Newton's 3rd Law in the simulated space).
3. **Layered Audio (Transient + Body + Tail):**
   - *Transient* (sharp click/crack/whoosh at 0 ms) sells crispness.
   - *Body* (low-mid thump/crunch) sells weight.
   - *Pitch/Volume Randomization* (±5–10% pitch variation) prevents ear fatigue on rapid casts.
   - *Confirm Cue:* Distinct kill-confirm sound or crit chime so the player knows an enemy died without reading a health bar.
4. **Camera Impulse:** Short, directional, damped camera kick (not prolonged chaotic jitter). Scale intensity with damage ratio and **always** cap/damp overlapping shakes so AoE multi-hits don't cause motion sickness.

---

## 5. Camera Feel & Spatial Grounding

- **Look-Ahead / Lead:** Shift camera slightly toward movement direction or cursor/aim vector so the player sees *more ahead than behind* (critical for ranged/top-down ARPGs).
- **Smooth Damping with Deadzone:** Prevent micro-jitter on tiny player adjustments while keeping up smoothly with dashes/teleports.
- **Occlusion & Framing:** Never let foreground pillars, walls, or giant spell VFX hide the player silhouette or incoming enemy telegraphs.
- **Consistent Grounding:** Contact shadows (blob shadows) under characters, floating enemies, and airborne projectiles are mandatory in 3D/top-down spaces—without them, players cannot judge spatial depth or landing zones.

---

## 6. Diagnostic Checklist & Anti-Patterns

| Anti-Pattern | Symptom | Root Cause | Concrete Fix |
| :--- | :--- | :--- | :--- |
| **"Floaty / Mushy" Combat** | Attacks pass through enemies like air | No hitstop, no hit-flash, no knockback, weak audio transient | Add 2-frame white hit-flash, directional knockback impulse, layered impact SFX, and 40–60 ms local hitstop on heavy hits |
| **Dropped Inputs / Clunky Controls** | Player presses dash/cast and "nothing happens" | Missing input buffer or uncancelable tail frames in recovery | Add 100–120 ms input buffer and allow dash/dodge to cancel the final 30–50% of cast recovery |
| **Juice Overload / Visual Soup** | Player takes unfair damage during big combos | Full-screen shake, opaque particles, global hitstop on rapid ticks | Switch to local hitstop, cap camera trauma, use additive/translucent or ground-hugging VFX, keep enemy telegraph layer above player VFX |
| **Sliding / Ice-Skating Movement** | Avatar overshoots targets or feels disconnected from feet | Low deceleration, animation speed uncoupled from ground velocity | Increase stop deceleration (release < 0.12 s), sync footstep SFX/dust and walk cycle speed to actual velocity |
| **Weightless Heavy Attacks** | Giant meteor/slam feels identical to basic bolt | Missing anticipation windup, no camera thump, uniform audio pitch | Add distinct anticipation pose + charge audio, heavier bass impact + subtle camera punch + ground decal/crater linger |
| **Depth Misjudgment (3D/Top-Down)** | Player whiffs projectiles or misreads AoEs | Missing contact shadows, ambiguous hitbox vs. visual scale | Add crisp ground shadows and ring/telegraph decals matching exact collision radius |
