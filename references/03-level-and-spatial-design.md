# 03 — Level Design, Spatial Psychology & Procedural Architecture

**Canon Foundation:** Christopher W. Totten (*An Architectural Approach to Level Design*), Scott Rogers (*Level Up!*), Derek Yu (*Spelunky*), Don Norman (*The Design of Everyday Things*), Jesse Schell (*The Art of Game Design*).

---

## 1. Metric Standardization (Design From the Player Outward)

Level geometry is not art—it is the **physical manifestation of player metrics**. Always audit levels against the avatar's exact mechanical measurements:

- **Avatar Unit ($U$):** Player collision width and height.
- **Standard Metric Ratios:**
  - *Single-lane corridor:* $\ge 2.5U – 3U$ wide (allows dodging/passing without getting snagged on corners).
  - *Combat arena diameter:* Usually **$1.5\times$ to $3\times$ the player's standard weapon/spell range** (small enough that ranged enemies matter, large enough that kiting/flanking exists).
  - *Cover / Pillar width:* $1.5U – 3U$ (wide enough to break line of sight cleanly, narrow enough that enemies can flush the player out within 2–3 seconds).
  - *Gap / Ledge / Dash distances:* Establish 3 canonical sizes—**Safe** (70% of max jump/dash), **Skill** (85–90%), and **Impossible** (> 120%)—so players instantly read what is traversable without guessing.
- **Golden Rule:** Never change player speed, dash distance, or camera FOV without re-auditing level metrics.

---

## 2. Spatial Psychology & Architectural Tools (Totten)

Great levels communicate silently through architecture before a single UI waypoint appears:

| Tool | Definition | Player Effect / Design Use |
| :--- | :--- | :--- |
| **Landmarks ("Weenies")** | Tall, high-contrast, silhouette-distinct visual anchors visible from afar | Gives effortless spatial orientation, subconsciously pulls player toward goals without HUD arrows |
| **Sightlines & Framing** | Doorways, arches, alleys, and camera angles that frame a preview of upcoming threats or rewards | Builds anticipation, lets players form tactical plans *before* entering danger, creates "aha!" moments when looping back |
| **Prospect & Refuge** | *Refuge* = tight, sheltered safe vantage; *Prospect* = open, exposed space with wide visibility | Alternating refuge → prospect creates natural stealth, ambush, and breath-holding tension; pure open fields feel exposed and flat |
| **Enclosure & Release** | Moving from cramped, low-ceiling corridors into expansive rooms/vistas | Controls emotional pacing—tight spaces raise claustrophobic tension; wide spaces deliver awe, relief, or boss spectacle |
| **Leading Lines & Lighting** | Floor patterns, cables, torches, color contrast, and light-vs-shadow pools | Guides the eye naturally toward exits, interactive objects, and critical paths (players walk toward light and warm contrast) |
| **Affordances & Negative Space** | Clear, uncluttered walkable silhouettes vs. visually distinct blocked/hazard zones | Prevents "where can I walk?" confusion; empty space is required so focal points and combat telegraphs can breathe |

---

## 3. Level Flow, Topology & Combat Arena Geometry

### Macro Layout Topologies
- **Linear / Bead-on-a-String:** Maximum pacing control, tight spectacle, low replayability.
- **Hub-and-Spoke:** Strong orientation, player choice of challenge order, clear progression anchor.
- **Looping / Interconnected (Dark Souls / Metroidvania):** Unlocking shortcuts back to earlier landmarks creates immense satisfaction and mental-map mastery.
- **Swiss Cheese / Multi-Lane Arena (Combat / FPS / ARPG):** Multiple interconnected loops, flanks, and elevation shifts—*never* force players into dead-end corners unless intentionally designing a trap.

### Combat Arena Design Checklist
Audit every combat space against these 5 spatial rules:
1. **No Unintended Infinite Kite Loops:** A single round pillar in a giant empty box lets the player run circles forever. Break circular kiting with flanking lanes, cross-fire lines, or enemies that cut corners/zone.
2. **Sightline Breakers (Cover) With Trade-Offs:** Cover should protect from *one* angle while leaving another angle vulnerable (forcing movement rather than permanent camping).
3. **Environmental Interactivity / Hazards:** Choke points, explosive barrels, pits, slow zones, or destructible cover turn geometry into an active weapon for *both* player and enemies.
4. **Spawn Visibility & Fair Entry:** Enemies should never spawn silently directly behind the player's back or inside unavoidable overlap—use visible portals, doors, drops, or telegraphed spawn rings.
5. **Clear Boundary Signaling:** Arena walls, ledges, and invisible blockers must be visually unmistakable so players never die because they snagged on a decorative rock or invisible wall.

---

## 4. Pacing & Teaching Through Level Structure

### The 4-Step Beat Structure (*Kishōtenketsu* / Nintendo Design / Rogers' Rule of 3)
Every new mechanic, hazard, or enemy should follow a 4-beat spatial arc:
1. **Introduce (Safe):** Present the element in isolation with low/zero penalty so the player experiments and groks the rule safely.
2. **Develop (Challenge):** Combine it with light pressure (timing, distance, or basic enemies) to test mastery.
3. **Twist (Combine/Invert):** Pair it with a *second* mechanic or flip expectations (e.g., moving platforms + shooting enemies, or fire hazards + ice bridges).
4. **Climax / Release:** High-intensity culmination test, followed immediately by a breather space (loot, vista, quiet corridor) so the player processes victory.

### Intensity Waveform
A level should resemble a **sawtooth wave rising toward a climax**, not a flat line:
- **Peak (Combat / Puzzle / Platforming climax)** → **Valley (Exploration / Loot / Safe Sightline / Lore)** → **Higher Peak**.
- Constant 10/10 intensity numbs the player within 5 minutes (emotional flatlining).

---

## 5. Procedural Generation Design Rules (Derek Yu — *Spelunky*)

Pure mathematical noise creates mush ("oatmeal problem": every level is mathematically unique yet experientially identical). Audit proc-gen against Yu's rules:

1. **Guarantee the Critical Path First:** Generate a solvable start-to-exit spine *before* filling side rooms, ensuring the player is never soft-locked by impossible geometry.
2. **Authored Chunks Over Pure Randomness:** Assemble levels from hand-designed room templates/micro-chunks (with internal variation slots and random mirrors/flips) so deliberate architectural flow, sightlines, and sight-gags survive generation.
3. **Controlled Chaos via Systemic Rules:** Excitement comes from *consistent rules colliding* (e.g., an arrow trap + a shopkeeper + a bomb), not arbitrary random numbers.
4. **Readability Over Complexity:** Procedural layouts must have *even cleaner* visual affordances and landmarks than hand-crafted levels, because the player cannot memorize them in advance.
5. **Macro Variety & Biomes:** Shift geometric grammar (vertical shafts vs. wide arenas vs. tight mazes) and hazard rules across stages so later levels feel structurally distinct, not just palette-swapped.

---

## 6. Diagnostic Checklist & Anti-Patterns

| Anti-Pattern | Symptom | Root Cause | Concrete Fix |
| :--- | :--- | :--- | :--- |
| **The Flat Football Field** | Combat feels identical everywhere; player just circles backwards | No cover, choke points, elevation, or sightline breaks | Add asymmetric sightline-breaking cover, 1–2 flank corridors, and a central landmark/hazard that contests space |
| **Unfair Snagging / Corner Catch** | Player dies while strafing/dodging because they hit tiny prop geometry | Decorative collision boxes protruding into walkable lanes; tight corridors | Simplify collider shapes (smooth capsules/beveled walls), widen lanes to $\ge 3U$, disable collision on small floor clutter |
| **Navigation Confusion ("Where do I go?")** | Players wander aimlessly or constantly stare at minimap | Missing landmarks, uniform lighting, indistinguishable corridors | Establish a clear landmark visible from junctions, light the critical path brighter/warmer than dead ends, differentiate zones by color/silhouette |
| **Flatline Pacing** | Players feel exhausted or bored halfway through a stage | Back-to-back identical combat rooms with no relief or variation | Insert short refuge/traversal beats between fights; alternate tight claustrophobic encounters with open multi-angle arenas |
| **Procedural "Oatmeal"** | Runs blur together despite random layouts | Pure noise placement without hand-authored room grammar or landmarks | Build a library of distinct modular room archetypes (ambush, gauntlet, treasure vault, vertical drop) and enforce pacing rules between them |
| **Blind Leap / Off-Screen Cheap Shot** | Player gets hit immediately upon entering a room or dropping down | Broken sightlines; enemies aggro before entering player viewport | Give entry refuge zones, pan camera slightly forward/downward, gate enemy aggro to camera visibility + short reaction grace |
