# Ashen Kata: Combat Philosophy & How It Plays in Practice

> **Tags:** #design-bible #combat-philosophy #ashen-kata #godot4
>
> **Core Pitch:** *3D Street Fighter meets wuxia turn-stealing* — a high-tempo duellist where offence and defence overlap continuously, neutrality lives inside sword range, and parrying resets the floor so both fighters must earn the next exchange.

## 1. The Core Philosophy: Stealing Turns & Earned Resets

Most modern Soulslikes are built on polite musical chairs. In *Elden Ring*, the boss performs a five-second solo, you roll out of the room, and when the music stops you walk back in to claim two swings before repeating. *Sekiro* shrinks the physical distance and dresses the waiting up as clashing steel, yet it still traps you inside a rigid rhythm: stand there, tap deflect ten times until a glowing red dot appears, and only then receive permission to deal real damage.

*Ashen Kata* rejects that waiting room. Think of a duel not as taking turns on a chessboard, but as a heated argument or a *Street Fighter* match played in three dimensions. **Safety does not live five metres away from the enemy; it lives inside sword range.** You do not defeat a boss by surviving their combo until they tire out—you defeat them by blocking to read their cadence, deflecting to break their momentum back to neutral, and using sharper timing, positioning, or skills to seize the next beat before they can.

To keep this relentless flow from collapsing into either mindless button-mashing or passive "parry-slop," the entire game rests on three structural promises:

1. **Dual-Threat Damage (HP Kills, `Ardour` Accelerates):** Every clean unblocked slash takes a real, unmistakable chunk out of the enemy's Vitality bar. Pure spacing and aggressive swordsmanship can kill a boss on their own. Meanwhile, the bidirectional **`Ardour`** bar (`0 ← 100 → 150`) acts as a high-skill accelerator: breaking an enemy's `Ardour` to `0.0` triggers a massive freeform stagger window and burst damage, while your own clean mastery pushes `Ardour` above `100.0` into **Sovereign Overflow** to unlock duel-altering `F` Rites.

2. **Any-to-Any Cancel Flow (Zero Dead Recovery):** Animations do not force you to wait through slow return-to-idle tails. The instant a hitbox closes, a short cancel window lets you snap straight into another slash, a weapon art, a deflect, a `Ghoststep`, or a **Flux Weapon Swap (`Q`)**.

3. **Honest, Symmetric Rules (Zero Cheap Hyperarmour):** Humanoid enemies obey the exact same physics, `ImpactTier` clashes, `Ardour` economics, and parry resets that you do. They never silently turn on invincible frame-1 hyperarmour just to steal their turn back—and neither fighter gets a free, uncontested advantage from a single parry alone.

## 2. The Core Mechanics at a Glance

The table below summarises the main verbs and why each one exists to protect turn-stealing flow rather than passive waiting.

| Mechanic | How It Works | Why It Exists | 
| ----- | ----- | ----- | 
| **Block (`is_guarding`)** | Default survival tool. Absorbs hits at an `Ardour` cost governed by `guard_stability`. | Lets beginners survive unfamiliar strings and learn boss rhythms without instant trial-and-error death. Holding it too long cracks your `Ardour` to `0.0`, so turtling only borrows time. | 
| **Tap-Deflect / Parry (`is_deflecting`)** | Tight `0.16s–0.20s` tap window with whiff lag (`~0.22s`) and spam decay (rapid re-taps shrink the window toward `~0.06s`). Triggers a **symmetric Neutral Reset** (`~0.25s–0.40s`) with separation for *both* fighters. | Kills both passive parry-fishing and free stun loops. Parrying halts the opponent's combo, buys space for both sides to compose themselves, and pushes `Ardour` toward `100 → 150`—yet **neither side owns priority** afterward. | 
| **`Ghoststep` (`Space`)** | Fast directional displacement with brief startup i-frames (`~0.12s`). | Keeps dodging focused on *physical positioning* around sweeps, grabs, and slams instead of ghost-phasing through giant weapons. | 
| **Guard Points (`Q` / Counter)** | `4–6` frames of automatic deflection baked into the startup spin of **Flux Weapon Swap (`Q`)** and **Earth-Anchor Counter**. | Lets players halt incoming pressure *mid-offence* and reset spacing without dropping their aggressive posture, mimicking *Monster Hunter*'s Charge Blade. | 
| **Impact vs. Armour (`1–4` vs. `0–3`)** | Three-way comparison on every hit (`>`, `==`, `<`). | Stops light attacks from endlessly stun-locking heavy foes while giving every weapon tier and heavy skill a clear tactical job. | 

## 3. How a Fight Actually Plays Out in Practice

Instead of reading dry rules, picture yourself standing on a stone terrace opposite a **High-Tempo Humanoid Duellist** (`base_armour_tier = 1`). Here is how every major choice—and every enemy response—unfolds frame by frame.

### Scenario A: Opening the Exchange (Blocking vs. Parrying to Neutral)

The duellist steps in and opens with a clean three-hit sword cadence.

* **If you panic and hold Block (`is_guarding`):** You survive completely intact while learning the timing of hits one, two, and three. However, each blocked strike visibly drains your `Ardour` down from `100.0`. Keep doing this across two strings and you will hit `0.0` (`ardour_broken`), eating a heavy stagger. Block keeps you alive, yet it immediately whispers: *stop borrowing time and break their rhythm.*

* **If you mash Deflect blindly:** The anti-mash rules catch you. Rapid taps trigger **spam decay** (shrinking your window toward `~0.06s`) and leave you exposed during the `~0.22s` whiff-recovery lag when your guard drops. You eat the second blade cleanly to the ribs.

* **If you time one crisp Tap-Deflect (`is_deflecting`):** Steel rings out with a brief hit-stop and sparks—and **both blades push apart into a symmetric Neutral Reset (`~0.25s–0.40s`)**. You do *not* get a canned *Elden Ring* riposte cutscene, and you do *not* get handed a guaranteed free counter-turn on plus frames. Instead, the parry stops the duellist's momentum dead, creates clean breathing room, nudges your `Ardour` upward toward `100 → 150`, and gives *both* fighters a split-second beat to compose themselves. What happens the instant that beat ends is a pure neutral mind game: step in fast with `L1` to steal the initiative, read their next lunge with a `Tier 3` skill, or reset your spacing with `Ghoststep`.

### Scenario B: Pressuring the Enemy (The Three-Way Clash)

You win the beat out of neutral, step inside blade range, and begin your finite five-stage katana chain (`L1 → L2 → L3 → L4 → L5`).

* **When your `attack_tier == effective_armour` (Light Flinch):** Your `L1` katana slash (`Tier 1`) hits the duellist in neutral (`armour_tier = 1`). Because they are equal, they do not fly backward out of reach; they snap with a crisp directional upper-body flinch (`ProceduralHitFlinchModifier`), take real HP damage, and stay glued right inside your sword arc for `L2`.

* **When your `attack_tier < effective_armour` (Hyper-Armour Power-Through):** Suppose you keep swinging `L1` blindly while a Heavy Commander winds up an armoured overhead (`armour_tier = 2`). Because `1 < 2`, your light slash still deals full HP and `Ardour` damage with a subtle micro-twitch for feedback, **but it does not stop their swing**. If you do not cancel into a Deflect (to reset to neutral), a `Ghoststep`, or a `Tier 3` skill, their hammer is coming straight down on your head.

* **When your `attack_tier > effective_armour` (Full Stagger):** Mid-string after `L2`, you press `C` to fire a two-stage compound skill (`RisingMoon`, `Tier 3`). Because `3 > 1` (or `3 > 2`), your blade physically overpowers their poise, interrupting their action with a full stagger and a synchronised backward slide—creating the exact same exhilarating momentum crack as shattering their `Ardour` to `0.0`.

### Scenario C: How the Enemy Fights Back Without Cheap Hyperarmour

What stops you from simply looping `L1 → L2 → L3 → L4 → L5` until a humanoid boss dies?

First, **your light chain is intentionally finite**: `L5` is a dramatic finisher with no `next_attack` loop. If you mash `LMB` mindlessly through `L5`, you hit a brief recovery flourish and hand the turn right back. Smart players cancel out of `L2`, `L3`, or `L4` into `X` (Gap-Closer), `C` (Guard-Breaker), `F` (Sovereign Rite), or `Q` (**Flux Weapon Swap**—which executes a snap-draw slash, switches to your secondary weapon's moveset, and refills a chunk of `Ardour`).

Second, humanoid bosses track a hidden **Pressure Threshold (`consecutive_hits_taken`)** rather than rolling secret parry dice:

| Consecutive Pressure | What the Humanoid Boss Does | How You Respond | 
| ----- | ----- | ----- | 
| **Hit 1** | Eats the slash (if caught recovering) or raises **Block** (`is_guarding`). | Keep pressing forward; your turn is alive and HP/guard damage is ticking. | 
| **Hit 2** | Holds **Block** (reduced HP and `Ardour` damage). | Prime moment to branch into a `Tier 3` guard-breaker (`C`) before they escape. | 
| **Hit 3+ (Reclaim Armed)** | Selects an honest, readable escape: **Acrobatic Disengage**, **Telegraphed Reclaim Clash** (`~0.35s` brace + sparks), or **Parry / `Ghoststep`**. | **Stop mashing.** Deflect their Reclaim Clash back to neutral, chase their disengage with `X`, or meet their reset cleanly. | 

Notice the symmetry when *either* side lands a parry:

* **If the boss Blocks:** *You keep your turn.* You keep driving their `Ardour` down while chipping real Vitality.

* **If the boss Parries (or if *you* Parry):** The exact same rule applies both ways. Blades knock apart into a crisp **`0.25s–0.40s` Neutral Reset**—giving both fighters space and a beat to compose themselves, with neither side owning priority. If you were greedily mashing `LMB`, you lose the next beat. If you read the parry and composed yourself, you are on completely equal footing to claim the next exchange.

### Scenario D: Spatial Threats, Heavy Strikes & Giants

Not every attack is a sword clash. Bosses weave three attack layers together—**Rhythmic Cadence** (parry/block checks), **Spatial Hijacks** (sweeps and high cuts meant to be jumped or ducked by skills like `RisingMoon`), and **Commitment Breakers** (delayed slams, grabs, and shockwaves).

* **When an enemy swings a low horizontal sweep:** Blocking works at high `Ardour` cost, or you can fire `RisingMoon` directly over the blade—evading the hitbox physically *while* slamming down on their skull.

* **When an enemy commits to a delayed overhead slam (`Tier 4`):** Remember *Sekiro*'s Guardian Ape rule. You can deflect the sweeping edge of a giant's glaive or forearm with a shower of sparks to reset momentum, **but you never stand still trying to parry a twenty-tonne torso slam.** You use `Ghoststep` diagonally behind their flank before the **lock-off window** closes—slipping physically out of the hitbox to punish their recovery tail.

* **When an enemy tracks your early dodge:** During wind-up, enemies rotate smoothly with a capped `rotate_toward()` turn budget driven by an animation `tracking_weight` curve. Dodge *the instant* they raise their arm and they pivot straight through your roll. Wait until `tracking_weight` cuts to `0.0` (`~5–9 frames` before impact), and your `Ghoststep` clears the blade effortlessly.

### Scenario E: Cashing Out Sovereign Overflow (`100 → 150 Ardour`)

Once your clean deflects, compound finishers, and **Flux Swaps** push `Ardour` past `100.0`, your blade enters its earned **Overflow** state. Instead of wasting that resource on "just another slightly stronger light string," pressing **`F` (Sovereign Rite)** unleashes a duel-altering payoff—shattering heavy armour plates, planting an unstoppable counter-stance, or firing a devastating execution burst into an `ardour_broken` foe while keeping you firmly in control of the camera and arena space.

## 4. Putting It All Together

Every piece of *Ashen Kata* points in the same direction:

* **Block** keeps you alive while you read.

* **Parrying (for both player and enemy)** is a **symmetric Neutral Reset**—halting momentum, creating space, and giving both fighters a beat to compose themselves rather than handing either side a free punish.

* **Finite 5-hit chains + Flux Weapon Swaps (`Q`)** turn aggression into constant improvisation.

* **Symmetric Pressure Thresholds** replace cheap AI hyperarmour with readable mind games and honest neutral battles.

It is not a slow game about surviving until the boss lets you play, nor a fishing contest for one magic parry button. It is a fast, lethal conversation where parrying puts both blades back at the centre of the room—and the sharper fighter earns the next sentence.