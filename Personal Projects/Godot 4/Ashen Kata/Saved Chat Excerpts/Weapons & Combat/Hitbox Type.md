✅ No rewrite needed—keep your current `WeaponTracer3D` intact and extend your hitbox pipeline with two small additions: a `reach_extension` float on `AttackProfile` (to stretch your blade rays past the steel tip for _Mortal Draw_-style arcs like `image_47fcfe.png`) and a permanent sibling `AoEHitboxModule` node (for instant slams, delayed explosions, and lingering world hazards). Because all three feed into your existing `Hurtbox3D` and `Combatant` nodes, your damage, `Mettle`, and hit-stop pipelines stay 100% unified.

  

### 🔍 1. Why You Should _Not_ Force One Hitbox to Do Everything

Right now, `WeaponTracer3D` interpolates rays between `hilt_marker` and `tip_marker`. That is surgical and accurate for physical steel, **but** trying to bend thin blade rays into round shockwaves or lingering fire pools turns clean math into spaghetti.

  

Instead, let each spatial shape do the exact job it was built for:

  

- → **Physical & Extended Blade Arcs (`WeaponTracer3D`):** Swept rays along the blade vector—ideal for katana slashes and huge _Mortal Draw_ energy arcs.
    
- → **Instant AoE Blasts & Travelling Waves (`AoEHitboxModule`):** 3D sphere, box, or cylinder volume queries (`intersect_shape`) triggered on specific animation frames.
    
- → **Lingering Hazards & Delayed Detonations (`AoEHitboxModule._physics_process`):** Self-contained world-space timers managed by a permanent child node on your Player/Boss so hazards keep ticking even after `AttackState.exit()` runs.
    

### 🩸 2. Attacks Beyond the Sword's Tip (_Mortal Draw_ in `image_47fcfe.png`)

Look at `image_47fcfe.png`: Wolf's physical katana is only about a metre long, yet the crimson-black _Mortal Draw_ arc sweeps nearly three metres out in front of him.

  

You do **not** need a separate projectile node to pull this off. Add one single property—`@export var reach_extension: float = 0.0`—onto `AttackProfile.gd`, and update `_sample_blade_points()` in `WeaponTracer3D.gd` by three lines:

  

GDScript

```
func _sample_blade_points() -> Array[Vector3]:
	var points: Array[Vector3] = []
	var start: Vector3 = hilt_marker.global_position
	var raw_end: Vector3 = tip_marker.global_position

	# Extend past the physical tip along the blade's axis when reach_extension > 0
	var extension: float = _active_profile.reach_extension if _active_profile != null else 0.0
	var blade_dir: Vector3 = (raw_end - start).normalized()
	var end: Vector3 = raw_end + (blade_dir * extension)

	for i in range(ray_count):
		var t: float = float(i) / float(ray_count - 1)
		points.append(start.lerp(end, t))
	return points
```

⚔️ `dynamic tip projection`: _extending the endpoint of `WeaponTracer3D`'s ray fan along the hilt-to-tip vector based on `AttackProfile.reach_extension`, turning a standard katana into a long-range anime slash arc with zero extra scene nodes._

  

Best of all, your `ImmediateMesh` debug ribbon automatically stretches out to `end` too—so you will literally see the giant crimson arc in 3D space while tuning your frames!

  

### 💥 3. Instant AoE Attacks (Hammer Slams & Ground Shockwaves)

For a warhammer crater, a `RisingMoon` landing shockwave, or a boss stomp, attach a permanent **`AoEHitboxModule`** (`Node3D`) right beside `WeaponTracer3D` on your character, and add an `@export var aoe_shapes: Array[AoEShapeData]` list onto `AttackProfile.gd`.

  

When your `AnimationPlayer` hits the slam frame and calls `trigger_aoe(0)`, `AoEHitboxModule` runs a single `space_state.intersect_shape()` check (Sphere, Cylinder, or Box) at a named socket like `&"BladeTip"` or `&"Feet"`.

  

Here is the catch: **if your hammer blade hits an enemy on Frame 20 and spawns an AoE shockwave on Frame 21, that enemy would get hit twice unless both hitboxes share memory.**

  

🛡️ `swing hit deduplication`: _passing a single `_swing_hit_list` dictionary between `WeaponTracer3D` and `AoEHitboxModule` during an attack so an enemy cleaved by the steel blade isn't double-hit by the same swing's dust shockwave._

  

- **Set `share_swing_hits = true`** for physical impact shockwaves (anyone missed by the blade still gets clipped by the shockwave).
    
- **Set `share_swing_hits = false`** for multi-stage magic/bloodflame arts where the slash hits first and a second blast is _supposed_ to hit them again.
    

### 🔥 4. Lingering Attacks & Travelling Waves (Fire Trails & _Moonveil_ Beams)

What if a skill leaves burning embers on the ground for 3 seconds, plants a delayed blood-explosion that detonates 0.6 seconds after you dash away, or fires a travelling crescent wave across the floor?

  

Because **`AoEHitboxModule` lives permanently on your Player/Boss** (unlike `AttackState`, which shuts down the instant you cancel into `DeflectState` or `LocomotionState`), it can maintain a lightweight array of active world-space zones inside `_physics_process(delta)`:

  

- → **Delayed Detonations (`delay > 0.0`):** `AoEHitboxModule` snapshots the world position when triggered, counts down `delay`, runs `intersect_shape()` once at `0.0s`, spawns the explosion VFX, and removes the entry.
    
- → **Lingering Hazards (`duration > 0.0`):** Keeps checking `intersect_shape()` every `tick_interval` (e.g., every `0.25s`) in world space until `duration` expires—even if you are already across the arena fighting someone else.
    
- → **Travelling Waves (`move_speed > 0.0`):** Advances a world-space `Transform3D` forward along `forward_dir * move_speed * delta` each physics tick, hitting each enemy once (`_hit_combatants`) as the wave passes through them.
    

### 🎯 Next Step

You now have the complete picture of how **Steel Rays (`WeaponTracer3D`)**, **Extended Blade Arcs (`reach_extension`)**, and **Spatial / Lingering Zones (`AoEHitboxModule`)** fit together without touching a single line of your existing FSM.

  

Would you like to **write `AoEShapeData.gd` and `AoEHitboxModule.gd`** (plus add `reach_extension` to `AttackProfile.gd`) right now so your hitbox toolkit is 100% complete, or wire up **`SkillProfile.gd`, `WeaponData.gd`, and `PlayerLoadout.gd`** first?