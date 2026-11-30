✅ **Summary:** In `[http://www.youtube.com/watch?v=mgBVAV3n0lU](http://www.youtube.com/watch?v=mgBVAV3n0lU)`, the creator's main criticism is what he calls _"parry slop"_ and _"roll slop"_—modern action games lazily copy-pasting free, zero-risk parries, invincible dodge rolls, and identical _Sekiro_-style stagger meters onto every boss until combat degenerates into tapping `L1` ten times in a row just to earn a standard DPS window [[04:48](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=288)]. According to him, _Metal Gear Rising_ (alongside _Dragon's Dogma_'s Mystic Knight and _Monster Hunter_'s Charge Blade) avoids feeling soulless because **parrying isn't the whole game—it is an active, skill-gated gateway into a signature mechanic** (like _Blade Mode_ slicing) rather than a passive waiting game [[03:32](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=212)].

  

### 🎯 1. What He Actually Hates About Modern "Parry Slop"

Strip away the rants about specific studios, and his critique in `[http://www.youtube.com/watch?v=mgBVAV3n0lU](http://www.youtube.com/watch?v=mgBVAV3n0lU)` boils down to **four lazy design habits** that make modern action games feel copy-pasted [[05:48](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=348)]:

  

- **1. The _Sekiro_ Stagger Treadmill (`L1 × 10 → DPS Phase`):** Every modern action game—including _Phantom Blade Zero_, _Mortal Shell 2_, and _Marvel's Wolverine_—forces you to stand still and parry a long string of attacks just to empty a stagger bar before you are finally "allowed" to deal real damage [[04:48](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=288)].
    
- **2. Zero-Risk, Zero-Cost Defences:** Parrying and invincible dodge rolling cost virtually nothing, have generous forgiveness windows, and carry almost zero ending lag—turning combat into passive Simon Says rather than tactical positioning [[11:17](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=677)].
    
- **3. Copy-Pasted Colour Traffic Lights:** Almost every game gives enemies the exact same three-colour rulebook—normal attacks (parry/block), **Red** flashes (unblockable; dodge), and **Blue/Green** flashes (parry for bonus)—so players already know how to beat a brand-new game before the tutorial ends [[10:17](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=617)].
    
- **4. Dodging as Phase-Shifting Instead of Positioning:** Modern dodge rolls grant massive invincibility frames (`i-frames`) that let you phase straight through giant swords and explosions, completely erasing spatial footwork [[16:28](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=988)].
    

### ⚡ 2. Why _Metal Gear Rising_ (And His Other Favourites) Feel Memorable

So why does he praise _Metal Gear Rising_, _Dragon's Dogma_'s Mystic Knight, and _Monster Hunter_ in the exact same breath? Because in all three, **defence is an active offensive weapon, not a passive tax** [[03:32](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=212)]:

  

- **🗡️ _Metal Gear Rising_ (Parry → _Blade Mode_ Payoff):** You don't parry ten times just to earn three basic square-triangle swings; a clean parry triggers a visceral counter that cracks the enemy open for **_Blade Mode_**—a signature mechanical payoff where you manually aim and slice enemies to ribbons to rip out their fuel cells [[03:32](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=212)].
    
- **🔮 _Dragon's Dogma_ — Mystic Knight (Setup + Parry Synergy):** Parrying alone does very little [[12:52](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=772)]. You have to actively maintain elemental shield and weapon enchantments _and_ drop a floating _Great Magic Cannon_ orb first—so when you land a perfect parry, your shield fires homing bolts straight into your own orb, detonating a storm of projectiles [[13:12](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=792)].
    
- **🛡️ _Monster Hunter_ — Charge Blade (Guard Points & Weapon Morphing):** Defence is woven _inside_ your attack animations via **Guard Points** (brief frames during morph slashes where your shield blocks automatically), feeding kinetic energy into phials that transform your sword and shield into a giant buzzsaw axe [[21:15](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=1275)].
    

⚙️ `signature payoff`: _a distinct, game-defining mechanic unlocked by a successful parry or counter, rather than simply resetting back to your ordinary light-attack string._

  

### 🛡️ 3. How to Make _Ashen Kata_ Avoid "Parry Slop" (Without Rebuilding Your Engine)

Here is the good news: your own observation after actually playing _Sekiro_—that it isn't just passive `L1` mashing, but reading attacks and answering with the right spatial response—already puts you ahead of the clones he is complaining about.

  

To make _Ashen Kata_ feel unmistakably original rather than _"discount Sekiro #47"_, apply **four concrete adjustments** to the combat rules we have already designed:

  

- **1. Make Parrying Costly or Risky on Whiff (Kill `L1` Spam):**
    
    - He specifically points out that parries feel brainless when tapping block repeatedly has zero downside [[11:56](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=716)].
        
    - Give _Ashen Kata_'s deflect a crisp `160 ms` active window followed by a **`0.22s` recovery commitment** where your guard drops—so panicking and mashing `RMB` gets you clipped cleanly, while a single deliberate tap feels razor-sharp.
        
- **2. Turn Dodging Back Into a Positioning Tool (Not Ghost-Phasing):**
    
    - Instead of granting generous full-body `i-frames` that phase through giant greatswords [[16:28](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=988)], keep `Ghoststep` invulnerability ultra-brief (`0.12s` on startup only) and make its real power **directional displacement**—slipping _past_ a vertical slam or _under_ a high horizontal sweep (`RisingMoon`'s low crouch!) so physical hitboxes miss your body naturally.
        
- **3. Give Your Bidirectional `Mettle` Bar a True _Blade Mode_-Style Payoff (`100 → 150` Overflow):**
    
    - Right now, your `0–100` `Mettle` zone handles guard stability, while `100–150` unlocks your `F` **Sovereign Rite**.
        
    - Lean hard into his _Metal Gear Rising_ advice here [[28:29](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=1709)]: do **not** make `F` just a slightly flashier sword combo. Make crossing `100+ Mettle` via clean deflects and aggressive counters ignite your blade into an **Ashen Execution State**—unlocking unique mechanics like shattering enemy armour plates, pulling off your **Earth-Anchor Counter**, or unleashing a signature _Phantom Edge_ summon that completely alters the flow of the duel.
        
- **4. Embed "Guard Points" Into Your Wuxia Pirouettes & Flux Swaps:**
    
    - Steal his favourite trick from _Monster Hunter_'s Charge Blade [[21:15](https://www.youtube.com/watch?v=mgBVAV3n0lU&t=1275)]: place **4–6 frames of automatic deflection (`Guard Point`)** on the startup spin of your **Flux Weapon Swap** (`Q`) and on the blade-plant frames of your **Earth-Anchor Counter**.
        
    - Suddenly, players aren't pausing their offence to press a "parry button"—they are parrying _mid-combo_ by timing their weapon morphs and counter-stances right through the boss's swing.
        

### 🎯 Next Step

Look how cleanly that ties everything together: **punishing `RMB` mash with whiff lag**, **keeping `Ghoststep` focused on physical hitbox positioning**, and **baking Charge Blade-style Guard Points into your Flux Weapon Swap and Earth-Anchor Counter** immediately separates _Ashen Kata_ from generic parry clones.

  

Which of those mechanics would you like to wire into your Godot codebase next—adding **Guard Point frames to `AttackProfile` / `Combatant.gd`**, or finishing **`SkillProfile.gd`, `WeaponData.gd`, and `PlayerLoadout.gd`** so you can plug in `Katana.Skill:RisingMoon` and your Earth-Anchor Counter?