---
title: Region 1 Master Build Checklist — Ashen Kata
tags:
  - ashen-kata
  - godot4
  - level-design
  - terrain3d
  - checklist
  - visuals
status: in-progress
target_hardware: Intel i5-1155G7 / Iris Xe / 8GB RAM (Forward Mobile)
engine: Godot 4.7 (Terrain3D + Sky3D + LightmapGI)
---

# 🗺️ Region 1 Master Build Checklist (*Ashen Kata*)

> **Core Creative Direction:** **80% Weathered Gothic / Brutalist Stone** + **20% Austere Japanese Frontier** (*Sekiro* Ashina Outskirts / Hirata Estate + *Dark Souls III* Undead Settlement / Irithyll).
>
> **Core Rule:** Never dress the whole 1 km × 1 km–3 km map at once. Take **one 50 m × 50 m vertical slice in the main valley floor** through all 5 stages first, then repeat that exact blueprint outward.

---

## 🎯 1. Visual Architecture & Spatial Diagrams

### 🏔️ A. Vertical Height Hierarchy (Cross-Section)

<svg viewBox="0 0 760 220" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:760px;background:#161b22;border-radius:8px;border:1px solid #30363d;">
  <defs>
    <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#1e2a3a"/>
      <stop offset="100%" stop-color="#3b4d5e"/>
    </linearGradient>
    <linearGradient id="mist" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#4a6070" stop-opacity="0.0"/>
      <stop offset="100%" stop-color="#607585" stop-opacity="0.55"/>
    </linearGradient>
  </defs>
  <rect width="760" height="220" fill="url(#sky)"/>
  <!-- Outer Rim (150-300m) -->
  <polygon points="0,220 0,85 85,42 180,95 270,55 370,115 470,60 590,32 760,78 760,220" fill="#232c38"/>
  <!-- Mid Foothills / Tier 2 (60m) -->
  <polygon points="0,220 0,135 120,120 240,148 390,118 520,132 640,98 760,128 760,220" fill="#323d4a"/>
  <!-- Castle Keep Silhouette (Tier 3: 30-60m) -->
  <rect x="405" y="88" width="28" height="34" fill="#181f28"/>
  <polygon points="400,88 419,68 438,88" fill="#181f28"/>
  <rect x="433" y="98" width="18" height="24" fill="#181f28"/>
  <!-- Hero Peak (130m Miniboss Overlook) -->
  <polygon points="565,105 630,52 675,52 720,115" fill="#2b3440"/>
  <!-- Valley Floor (Tier 1: 0-20m) -->
  <rect x="0" y="176" width="760" height="44" fill="#2d3a2f"/>
  <!-- River / Pond -->
  <ellipse cx="265" cy="186" rx="75" ry="9" fill="#223b4a"/>
  <!-- Mist Layer -->
  <rect x="0" y="120" width="760" height="75" fill="url(#mist)"/>
  <!-- Labels -->
  <text x="18" y="198" fill="#d0d7de" font-size="11" font-family="sans-serif">Tier 1 (0–20 m): Valley Basin, Hamlet &amp; Pond</text>
  <text x="18" y="128" fill="#adbac7" font-size="11" font-family="sans-serif">Tier 2 (40–60 m): Foothills &amp; Watchtower</text>
  <text x="368" y="60" fill="#f0c674" font-size="11" font-family="sans-serif" font-weight="bold">Castle Keep (30–60 m)</text>
  <text x="580" y="42" fill="#e06c75" font-size="11" font-family="sans-serif" font-weight="bold">Hero Peak (80–130 m)</text>
  <text x="64" y="34" fill="#8b949e" font-size="10" font-family="sans-serif">Outer Rim (150–300 m, Zero Collision)</text>
  <!-- Eclipse Sun -->
  <circle cx="520" cy="48" r="14" fill="#e05a2b" opacity="0.85"/>
  <circle cx="520" cy="48" r="11" fill="#0d1117"/>
</svg>

### 🎨 B. Terrain3D Slope-Painting Mask (`0°–90°`)

<svg viewBox="0 0 700 160" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:700px;background:#161b22;border-radius:8px;border:1px solid #30363d;">
  <rect width="700" height="160" fill="#161b22"/>
  <!-- Flat Grass Slope -->
  <line x1="30" y1="120" x2="210" y2="112" stroke="#5a6340" stroke-width="10" stroke-linecap="round"/>
  <!-- Transition Dirt Collar -->
  <line x1="210" y1="112" x2="310" y2="82" stroke="#7a5d42" stroke-width="10" stroke-linecap="round"/>
  <!-- Steep Rock Cliff -->
  <line x1="310" y1="82" x2="395" y2="26" stroke="#76808a" stroke-width="10" stroke-linecap="round"/>
  <!-- Flat Upper Shelf -->
  <line x1="395" y1="26" x2="540" y2="26" stroke="#5a6340" stroke-width="10" stroke-linecap="round"/>
  <!-- Pond Basin -->
  <line x1="540" y1="26" x2="670" y2="120" stroke="#423326" stroke-width="10" stroke-linecap="round"/>
  <!-- Callouts -->
  <text x="45" y="142" fill="#a5b378" font-size="11" font-family="sans-serif">Grass (`0°–25°`) · Albedo `#5a6340`</text>
  <text x="195" y="64" fill="#d2a679" font-size="11" font-family="sans-serif">Dirt Collar (`20°–32°`)</text>
  <text x="200" y="78" fill="#8b949e" font-size="10" font-family="sans-serif">Opacity 25%–35%</text>
  <text x="370" y="64" fill="#c9d1d9" font-size="11" font-family="sans-serif">Bare Rock (`32°–90°`)</text>
  <text x="370" y="78" fill="#8b949e" font-size="10" font-family="sans-serif">+ 3–4 Kitbashed Meshes</text>
  <text x="415" y="18" fill="#a5b378" font-size="10" font-family="sans-serif">Upper Path (`0°–25°`)</text>
  <text x="550" y="142" fill="#c2956e" font-size="10" font-family="sans-serif">Wet Mud Basin (`Roughness 0.2`)</text>
</svg>

### 🌐 C. The 4-Plane Frontier Horizon Illusion (*RDR2* Pattern)

<svg viewBox="0 0 760 120" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:760px;background:#161b22;border-radius:8px;border:1px solid #30363d;">
  <rect x="14" y="18" width="175" height="84" rx="6" fill="#233024" stroke="#5a6340"/>
  <text x="26" y="40" fill="#a5b378" font-size="11" font-family="sans-serif" font-weight="bold">PLANE 1 (0–300 m)</text>
  <text x="26" y="58" fill="#c9d1d9" font-size="10" font-family="sans-serif">Playable Terrain3D Basin</text>
  <text x="26" y="74" fill="#8b949e" font-size="10" font-family="sans-serif">• Full combat collision</text>
  <text x="26" y="88" fill="#8b949e" font-size="10" font-family="sans-serif">• Dirt road leads to edge</text>
  <line x1="189" y1="60" x2="205" y2="60" stroke="#8b949e" stroke-width="2"/>
  <rect x="205" y="18" width="175" height="84" rx="6" fill="#2d2620" stroke="#8c6d46"/>
  <text x="217" y="40" fill="#d2a679" font-size="11" font-family="sans-serif" font-weight="bold">PLANE 2 (300–450 m)</text>
  <text x="217" y="58" fill="#c9d1d9" font-size="10" font-family="sans-serif">Soft Natural Boundary</text>
  <text x="217" y="74" fill="#8b949e" font-size="10" font-family="sans-serif">• Broken bridge / deep river</text>
  <text x="217" y="88" fill="#8b949e" font-size="10" font-family="sans-serif">• Loose scree (48°–55°)</text>
  <line x1="380" y1="60" x2="396" y2="60" stroke="#8b949e" stroke-width="2"/>
  <rect x="396" y="18" width="175" height="84" rx="6" fill="#222a33" stroke="#53687e"/>
  <text x="408" y="40" fill="#8ab4f8" font-size="11" font-family="sans-serif" font-weight="bold">PLANE 3 (450 m–1.5 km)</text>
  <text x="408" y="58" fill="#c9d1d9" font-size="10" font-family="sans-serif">False-Playable Vista</text>
  <text x="408" y="74" fill="#8b949e" font-size="10" font-family="sans-serif">• Zero-collision outer skirt</text>
  <text x="408" y="88" fill="#8b949e" font-size="10" font-family="sans-serif">• Road &amp; smoke continue!</text>
  <line x1="571" y1="60" x2="587" y2="60" stroke="#8b949e" stroke-width="2"/>
  <rect x="587" y="18" width="159" height="84" rx="6" fill="#1c2128" stroke="#30363d"/>
  <text x="599" y="40" fill="#adbac7" font-size="11" font-family="sans-serif" font-weight="bold">PLANE 4 (Horizon)</text>
  <text x="599" y="58" fill="#c9d1d9" font-size="10" font-family="sans-serif">Aerial Perspective</text>
  <text x="599" y="74" fill="#8b949e" font-size="10" font-family="sans-serif">• Zero-texture slope shader</text>
  <text x="599" y="88" fill="#8b949e" font-size="10" font-family="sans-serif">• Blends into sky fog</text>
</svg>

---

## ⚙️ 2. Lighting, Atmosphere & Performance Baseline

### 💻 Hardware & Renderer Guardrails (Forward Mobile / Iris Xe)

- [x] Renderer set to **Forward Mobile** (skip `SDFGI`, `VoxelGI`, `SSR`, `SSAO`, `SSIL`, and screen-wide `Volumetric Fog`).
- [x] **All textures capped at `1K` (`1024 × 1024`)**, `Compress Mode: VRAM Compressed`, `Size Limit: 1024`.
- [x] **3-Map PBR Budget Only:** Import only `_Color` (Albedo), `_NormalGL` (always **GL**, never DX), and `_Roughness`. Skip `_Displacement` / `_Height` and preview JPGs.
- [ ] **Fix Grass Shiny Bug (`Terrain3D` Alpha Wetness):** On `Grass002_1K-PNG_Color.png` in the **Import** dock, set `Channel Remap → Alpha = 1.0 (One)` so `Shader_s2fv2` stops mistaking transparent gaps for puddles.
- [ ] **Shadows:** `PSSM 2 Splits`, `2048` or `4096` atlas, `Blend Splits: ON`, `Bias: ~0.05`, `Blur: 1.5–2.0`.
- [ ] **GI Mode:** `LightmapGI` (`Directional: OFF`, `Denoiser: ON`) on playable static geometry; set `GI Mode = Disabled` and `Cast Shadow = OFF` on distant outer vista meshes.
- [ ] **Reflections:** Place one `ReflectionProbe` per major courtyard/valley basin instead of `SSR`.
- [ ] **Distance Culling:** Enable `OccluderInstance3D` behind thick castle walls/cliffs and pause AI (`process_mode`) on enemies farther than `60–80 m`.

### 🌗 Sky3D & Eclipse Lighting Targets

- [ ] **Restored Midday Noon (Post-Boss):**
  - `Sun Energy`: **`2.5 – 3.2`** *(Avoid `5.0+` unless all albedos are darkened heavily)*
  - `Ambient Energy`: **`0.25 – 0.35`**
  - `Sky Contribution`: **`1.0`** *(Samples directional sky dome instead of flat blue fill)*
  - `Tonemap Exposure`: **`1.0 – 1.05`** (`AgX White: 9.5`, `AgX Contrast: 1.15–1.25`)
  - `Fog`: Exponential, `Depth Begin: 120–150 m+` so playable foreground stays crisp.
- [ ] **Cursed Eclipse Daytime (Pre-Boss State):**
  - `SunLight` tinted deep burnt-amber (`#e05a2b`), `Sun Energy: 2.2 – 2.8`.
  - Unshaded black eclipse disc + glowing corona billboard parented to `SunLight` forward vector.
  - Horizon scatter shifted toward bruised crimson-grey.
- [ ] **Darker Irithyll / Elden Ring Night:**
  - `Auto Exposure`: **`Off`** *(Unsupported in Forward Mobile; `Min: 110.0` crushes scenes black)*
  - `Camera Exposure` & `Tonemap Exposure`: **`1.0 – 1.05`** *(Never compensate with high exposure)*
  - `Moon Energy`: **`1.35 – 1.60`** tinted cool silver-blue (`#85b2f2`)
  - `Night Sky Contribution`: **`0.35`** (blends flat midnight slate-blue ambient `#1e344d` at `0.55` energy so shadows stay readable)
  - `Fog`: Exponential, cool teal-indigo (`#243d52`), `Density: 0.018`, `Aerial Perspective: 0.50–0.55`
  - **Temperature Contrast:** Warm amber `OmniLight3D` torches/lanterns (`#ff7a26`, `Energy: 3.5`, `Range: 10 m`, `Shadows: OFF`).

---

## 🏗️ 3. The 5-Stage Region Pipeline (Do In Order)

### Stage 1: Macro-Topology, Heights & Blockout
- [ ] Establish **base ground floor (`0 m`)** for the lower valley basin and river floor.
- [ ] Stamp **3–4 stepped walkable tiers** using `Terrain3D`'s Flatten brush (`25–35 m` wide fight pads).
- [ ] Connect tiers with **wide diagonal switchback ramps (`≤ 32°–35°` slope, `8–12 m` wide)** so combat cameras never snag.
- [ ] Carve **2–3 open V-shaped passes/valleys** through the border mountains with taller peaks staggered behind them (no closed circular "arena bowl").
- [ ] Build `Sightline Triangle` from spawn: 1 major landmark (`BigCastle` on ridge) + 2 secondary landmarks (broken bridge/aqueduct, cliffside watchtower or shrine).
- [ ] Greybox structures directly inside `Region1.tscn` using `CSGBox3D` / `CSGCombiner3D` (7-block cap per landmark) before extracting to separate `.tscn` / `.glb` files.
- [ ] Lock large invisible utility nodes (`Terrain3D`, `WaterVolume3D`, `LightmapGI`) with **`Ctrl + L`** so clicks pass straight through.
- [ ] Walk-test every ramp, courtyard, and bridge on foot with `Player` (target 60–90 seconds from spawn to castle gate).

### Stage 2: Ground Sculpting & Terrain3D Texture Painting (`50 m × 50 m` Slice First)
- [ ] Break up pool-table-flat valley floor with gentle bumps/dips (`Raise/Lower` brush, `Strength: 5%–10%`, wide size).
- [ ] Load the **4 Core 1K CC0 PBR Texture Slots** into **one flat** `res://assets/Textures/Terrain/` folder *(type `Color` in Godot's Filter Files bar to preview swatches)*:
  - [ ] **Slot 0 — Dark Mud / Rutted Earth** (`Ground037` / `Mud002`): Main roads, house footprints, pond shoreline.
  - [ ] **Slot 1 — Dead / Muted Olive Grass** (`Grass002` tinted `#5a6340` or `#4e4a36`, `Normal Depth: 0.20`): Flat walkable turf (`0°–25°`).
  - [ ] **Slot 2 — Dark Stratified Cliff Rock** (`Rock051` / `Rock063` / `Rock011` tinted `#9aa0a6`): Steep walls (`32°–90°`), low `UV Scale` (`0.15–0.25`).
  - [ ] **Slot 3 — Scorched Ash / Worn Gravel** (`Gravel023`): Transition collars, hearth pits, ruined castle approaches.
- [ ] Sweep flat ground (`Slope: 0°–25°`) with grass, steep cliffs (`Slope: 32°–90°`) with rock, and bridge the border with dirt/gravel (`Opacity: 25%–35%`, `Blend Sharpness: 0.2–0.4`).
- [ ] Paint a winding **2.5–4 m dirt footpath** linking hamlet → valley road → river bridge → watchtower → castle.
- [ ] Paint **dark mud & grime rings** directly beneath every building footprint and around the entire submerged pond basin + 2–3 m shoreline collar.

### Stage 3: Rock Kitbashing & Seam Hiding (The 90/10 Rule)
- [ ] Import **3–4 "All-Angle" rock/cliff `.glb` meshes** (Poly Haven 1K GLTF or Quixel/Fab LOD2) with `-col` collision.
- [ ] Stamp, tilt (`30°+`), rotate, and scale (`5×–15×`) along steep playable cliff corridors to hide stretched heightmap triangles.
- [ ] Bury rock bases slightly into the terrain slope; push clutter outward so combat roads stay `8–12 m` clear.
- [ ] Build caves/underpasses using `Terrain3D`'s **Hole brush** capped with reused 3D rock/arch meshes.
- [ ] Anchor tower/castle blockouts onto stepped dry-stone retaining walls (`ishigaki`) extended `2–3 m` downward into slopes.

### Stage 4: Selective Foliage Scatter (`Terrain3D → Meshes`)
- [ ] Replace chunky low-poly cartoon foliage near the player with **crossed alpha-cutout grass/reed cards** (4–8 triangles per clump).
- [ ] Foliage material: `Roughness: 1.0`, `Specular: 0.05`, `Backlight` tinted warm olive-gold (`#5c6334`), **Cast Shadows: OFF** on small tufts.
- [ ] Paint 3D grass tufts **selectively** — hugging dirt-path edges, rock bases, water shorelines, and muddy hollows (never carpeted uniformly like a lawn).
- [ ] Add dead trees, gnarled trunks, and pine silhouettes along ridges and framing road bends.

### Stage 5: Architecture Swap, Vista Polish & Final Bake
- [ ] Export greybox castle + local ground slope via `Scene → Export As... → glTF 2.0` as `REF_Greybox` in Blender.
- [ ] Model final modular kitbash pieces around `(0, 0, 0)` (6-piece kit: Wall Slab, Corner Pillar, Sloped Roof, Timber Beam, Stone Stairs, Archway).
- [ ] Re-import final `.glb` meshes into sub-scenes at `(0, 0, 0)`.
- [ ] Configure `ReflectionProbe`, bake `LightmapGI`, and tune final `Sky3D` + `Fog` + distant burning-village smoke ribbons.

---

## 🌍 4. Zone-by-Zone Scenery Ideas, Assets & Visual References

### 🏔️ A. Mountains, Passes & Outer Vista
- **Scenery Ideas:** Jagged basalt crags splitting open into V-shaped misty passes; narrow mountain stairways with broken wooden guardrails overlooking sheer drops; distant smouldering beacon towers on secondary ridges; windswept prayer flags or torn war banners snapping in the wind.
- **Visual & Reference Links:**
  - [Unsplash — Scottish Highlands Mist & Ridges](https://unsplash.com/s/photos/scottish-highlands-mist) *(olive turf → mud peat → slate crags)*
  - [Unsplash — Moody Volcanic Basalt Cliffs](https://unsplash.com/s/photos/dark-basalt-cliff) *(stratified rock layering)*
  - [Poly Haven — Free 1K Rock & Boulder Models](https://polyhaven.com/models/nature)
- **Assets Checklist:**
  - [ ] 3–4 reused angular cliff slab meshes (scaled `8×–15×`).
  - [ ] 1–2 jagged ridge spire / outcrop meshes.
  - [ ] Slide-back loose shale/scree slopes (`48°–55°`, `floor_max_angle = 45°`).
  - [ ] Low-poly outer skirt silhouette ring (`0 Collision`, `GI Mode: Disabled`, `Cast Shadow: OFF`).
  - [ ] Foreshortened distant ruins (`0.75×–0.85×` scale) + 2–3 billboarded rising smoke ribbons (`#ff5a14` ember base tint).

### 💧 B. Lakes, Ponds & Riverbanks
- **Scenery Ideas:** Murky, mirror-still mountain tarns reflecting the eclipsed sun; half-sunken stone *torii* or collapsed shrine footings jutting from dark water; bleached driftwood snags; a rotting flat-bottom skiff tied to a leaning mooring post; stepping stones leading to a tiny island shrine.
- **Visual & Reference Links:**
  - [Unsplash — Misty Dark Mountain Lake](https://unsplash.com/s/photos/misty-dark-lake)
  - [ambientCG — Mud & Wet Ground 1K PBR](https://ambientcg.com/list?category=Ground&sort=Popular)
- **Assets Checklist:**
  - [ ] Dark wet mud terrain paint (`Roughness: 0.15–0.35`) covering entire submerged basin + `2–3 m` collar.
  - [ ] Water shader `Foam Intensity / Edge Foam = 0.0`, deep murky olive-charcoal tint.
  - [ ] Rounded boulders & wet river pebbles (triplanar dark rock PBR, `Roughness: 0.3–0.5`).
  - [ ] Sparse dead reed/sedge alpha-card clusters hugging shallow edges.
  - [ ] Driftwood logs, broken wooden pier, mooring post, or abandoned rowboat.

### 🌊 C. Waterfall Basin & Gorge
- **Scenery Ideas:** Towering vertical basalt chute splitting two overhanging cliffs; mossy stone steps slick with spray descending to a dark plunge pool; an ancient stone footbridge arching right through the drifting mist curtain; rope-bound wooden scaffolding clinging to the gorge wall.
- **Visual & Reference Links:**
  - [Unsplash — Dark Gorge Waterfall Mist](https://unsplash.com/s/photos/iceland-dark-waterfall)
- **Assets Checklist:**
  - [ ] Deep concave plunge pool carved into a sheer cliff wall.
  - [ ] Layered cliff rock slabs framing both sides + jutting overhang lip at the top.
  - [ ] Scrolling dual-layer Voronoi/streak water ribbon mesh (transparent alpha fade at edges).
  - [ ] Soft mist sprites (`GPUParticles3D`) drifting at the plunge-pool base.
  - [ ] Wet dark basalt boulders ringing the splash zone (`Roughness: 0.15–0.25`).
  - [ ] Optional scrolling caustic shimmer (`max(0.0, -NORMAL.y)`) on downward-facing gorge overhangs.
  - [ ] `AudioStreamPlayer3D` looping waterfall roar with gentle distance attenuation.

### 🌲 D. Gloomy Forests & Mountain Trails
- **Scenery Ideas:** Leaning, dead-limbed cedars piercing low rolling valley fog; mossy fallen trunks forming natural trail archways; clusters of weathered stone lanterns (*tōrō*) guiding the player along hairpin turns at night; abandoned roadside shrines holding offering bowls and ash.
- **Visual & Reference Links:**
  - [Unsplash — Foggy Dead Cedar & Pine Forest](https://unsplash.com/s/photos/foggy-dark-pine-forest)
  - [Sketchfab — Search CC0/Downloadable Scans](https://sketchfab.com/search?features=downloadable&licenses=7c23a1ba438d4306920229c12afcb5f9&type=models)
- **Assets Checklist:**
  - [ ] 2–3 dead/gnarled tree trunks & dark cedar silhouettes (alpha-card branches).
  - [ ] Mossy fallen logs, tree stumps, and root clusters flanking road bends.
  - [ ] Fern / dead bush alpha-card clusters tucked around trunks.
  - [ ] Weathered Japanese stone lanterns (*tōrō*) marking path forks.
  - [ ] Drifting ash / dust motes (`GPUParticles3D` slow alpha sprites).

### 🏚️ E. Impoverished Valley Village (`house,small` Hamlet)
- **Scenery Ideas:** Sunken, rain-rutted mud lane flanked by leaning timber huts with sagging roofs; rectangular fallow terraced fields (`tanada`) bordered by low dry-stone bunds; a smoking blackened ruin at the village edge explaining why survivors fled; crooked split-rail fences, stacked firewood, and a single warm ember brazier anchoring the central crossroads.
- **Visual & Reference Links:**
  - [Unsplash — Abandoned Old Wooden Village](https://unsplash.com/s/photos/abandoned-wooden-village)
  - [Quaternius — Free CC0 Modular Ruins & Medieval Packs](https://quaternius.com/)
- **Assets Checklist:**
  - [ ] Clustered `house,small` dark-timber huts with steep weathered roofs.
  - [ ] Crooked split-rail wooden fences & stacked chopped firewood.
  - [ ] Broken wooden carts, empty crates, barrels, clay pots.
  - [ ] Cold stone fire-rings or burning braziers (`Emission: 4.0–6.0` + 1–2 shadowless amber `OmniLight3D`).
  - [ ] Collapsed wooden irrigation troughs & wilted reed/crop patches.

### 🏰 F. Castles, Watchtowers & Bridges (`BigCastle` / `Watch Tower` / `Gothic Bridge`)
- **Scenery Ideas:** Heavy battered *ishigaki* stone walls rising straight out of jagged cliffs; an asymmetric Gothic inner keep towering behind a collapsed arched viaduct; double-decker stone bridge (guarded top road + stealth lower support arch); soot-stained battlements draped with torn banners; a vast circular roof-less boss court framed by broken pillars directly beneath the overhead eclipse.
- **Visual & Reference Links:**
  - [Unsplash — Moody Gothic Castle Ruins](https://unsplash.com/s/photos/gothic-castle-ruins)
  - [Unsplash — Japanese Castle Stone Wall (Ishigaki)](https://unsplash.com/s/photos/japanese-castle-stone-wall)
- **Assets Checklist:**
  - [ ] `60%` heavy battered stone retaining walls (`ishigaki`) gripping mountain slopes.
  - [ ] `30%` curtain walls, buttresses, battlements, recessed archways (break flat walls every `10–15 m`).
  - [ ] `10%` steep dark-slate Gothic roofs, turrets, spires, torn swaying banners.
  - [ ] Worn stone cobble/gravel surrounding castles + blackened ash streaks below ruined towers.
  - [ ] 4 shared 1K PBR sets: Charred Wood, Weathered Stone, Dark Roof Tile, Rusted Iron.
  - [ ] Final Boss Arena (`30 m × 30 m` to `45 m × 45 m`, zero waist-high clutter near centre).

---

## 🔗 5. Master World Proxy & Region Transitions

- [ ] Keep `World_Macro_Vista.tscn` as the **Single Source of Truth** ("Doughnut & Hole" proxy pattern): hide only the current playable basin proxy chunk while leaving neighbouring basin silhouettes visible.
- [ ] Keep `Spawn_Start` and `Entrance_From_RegionX` as named **`Marker3D`** anchors.
- [ ] Connect neighbouring basins via a **30–50 m S-Bend Fog Chokepoint** (curved canyon, ruined viaduct tunnel, or vertical lift).
- [ ] Ramp `fog_density` (`0.035 → 0.14`) inside the chokepoint, load next basin with `ResourceLoader.load_threaded_request()`, `queue_free()` old basin **before** adding new one (8 GB RAM safety), then part fog (`0.14 → 0.030`).
---
# ✅ **I cannot embed Google Images screenshots directly inside this chat because there is no live image-retrieval tool active here—so rather than faking broken image links, below are verified developer portfolios, in-game wiki galleries, and** **`Terrain3D`** **texture-brush guides mapped straight to each biome in** **`region_1_master_build_checklist.md`****.**

  

Open the links side by side and drag your favourites straight into PureRef or your Obsidian board; where a gallery is fan-made or concept art rather than a raw gameplay capture, I have flagged it clearly.

  

---

### 🏔️ A. Mountains, Passes & Outer Vista

- **[_Ghost of Tsushima_](https://johngermann.artstation.com/projects)** **[&](https://johngermann.artstation.com/projects)** **[_Ghost of Yōtei_](https://johngermann.artstation.com/projects)** **[World Portfolio — John Germann (ArtStation)](https://johngermann.artstation.com/projects)** → Lead terrain artist's breakdown covering _Izuhara_, _Toyotama_, _Kamiagata_, and _Arrow Peak Shrine_, plus _Ghost of Yōtei_ world/rock studies.
    
- **[_Sekiro_](https://www.nexusmods.com/sekiro/mods/1572?tab=images)** **[Labelled Zone Screenshot Set — Nexus Mods Gallery](https://www.nexusmods.com/sekiro/mods/1572?tab=images)** → User-captured screenshots organised by area, including _Ashina Outskirts_, _Sunken Valley_, _Senpou Temple_, and _Fountainhead Palace_ (note: taken with a lighting-rework mod, so study silhouettes and mountain framing rather than base colour values).
    
- **[_Senpou Temple_](https://www.reddit.com/r/Sekiro/comments/tv72ky/never_noticed_you_could_see_ashina_castle_correct/)** **[to](https://www.reddit.com/r/Sekiro/comments/tv72ky/never_noticed_you_could_see_ashina_castle_correct/)** **[_Ashina Castle_](https://www.reddit.com/r/Sekiro/comments/tv72ky/never_noticed_you_could_see_ashina_castle_correct/)** **[Sightline Post — r/Sekiro](https://www.reddit.com/r/Sekiro/comments/tv72ky/never_noticed_you_could_see_ashina_castle_correct/)** → In-game community screenshot demonstrating cross-valley landmark sightlines between distant regions.
    
- **[_Ghost of Tsushima_](https://www.artstation.com/artwork/kDN1Nx)** **[— Kamiagata Warcamp Concept — Ian Jun Wei Chiew (ArtStation)](https://www.artstation.com/artwork/kDN1Nx)** → Official concept art showing bleak highland mood and encampment framing.
    

---

### 💧 B. Lakes, Ponds & Riverbanks

- **[_Elden Ring_](https://www.artstation.com/artwork/WBl0JE)** **[— Liurnia of the Lakes (Landscape Series) (ArtStation)](https://www.artstation.com/artwork/WBl0JE)** → PS4 in-game captures edited for colour grading, handy for studying lakeside scale and misty horizons.
    
- **[_Elden Ring_](https://www.artstation.com/artwork/WmEy8X)** **[— Liurnia Photo Mode (ArtStation)](https://www.artstation.com/artwork/WmEy8X)** → Direct _Elden Ring_ photo-mode screenshots of flooded terrain and distant spires.
    
- **[_Elden Ring_](https://www.artstation.com/artwork/X1Vnv3)** **[— Liurnia Environment Study (ArtStation)](https://www.artstation.com/artwork/X1Vnv3)** → Fan environment study focusing on how heavy fog simplifies distant bridge and academy silhouettes.
    

---

### 🌊 C. Waterfall Basin & Gorge

- **[_Ghost of Tsushima_](https://tsmith3d.artstation.com/projects/48NPak)****[: World & Waterfall Shots — Tyler Smith (ArtStation)](https://tsmith3d.artstation.com/projects/48NPak)** → Official world-team artist portfolio showing sculpted terrain, custom cliff/rock arrangements, rivers, streams, and waterfalls—probably the single closest AAA match to your `Terrain3D` workflow.
    
- **[_Ghost of Yōtei_](https://johngermann.artstation.com/projects)** **[Waterfalls & Rocks — John Germann (ArtStation)](https://johngermann.artstation.com/projects)** → Separate project folders specifically for waterfall and rock dressing.
    

---

### 🌲 D. Gloomy Forests & Mountain Trails

- **[_Bloodborne_](https://www.bloodborne-wiki.com/2024/08/hemwick-charnel-lane-gallery.html)** **[— Hemwick Charnel Lane In-Game Gallery (Bloodborne Wiki)](https://www.bloodborne-wiki.com/2024/08/hemwick-charnel-lane-gallery.html)** → Dedicated scenic and aerial in-game screenshots, great for studying muddy curving paths, twilight contrast, and cramped hilltop huts.
    
- **[_Bloodborne_](https://www.bloodborne-wiki.com/2024/08/forbidden-woods-gallery.html)** **[— Forbidden Woods In-Game Gallery (Bloodborne Wiki)](https://www.bloodborne-wiki.com/2024/08/forbidden-woods-gallery.html)** → Scenic in-game captures showing dense dark canopies, winding forest trails, and fog separation.
    
- **[_Senpou Temple, Mount Kongo_](https://www.artstation.com/artwork/bKY5Wg)** **[3D Recreation WIP (ArtStation)](https://www.artstation.com/artwork/bKY5Wg)** → Environment-art WIP built from _Sekiro_ in-game reference.
    

---

### 🏚️ E. Impoverished Valley Village (`house,small` Hamlet)

- **[_Dark Souls III_](https://www.artstation.com/artwork/G8rz4a)** **[— Undead Settlement 3D Scene (ArtStation)](https://www.artstation.com/artwork/G8rz4a)** → Fan-art 3D environment inspired by _Dark Souls III_'s grim starting settlement.
    
- **[_Ghost of Tsushima_](https://www.artstation.com/artwork/ZGllDx)** **[— Burnt Architecture — Amy Payne (ArtStation)](https://www.artstation.com/artwork/ZGllDx)** → Official senior materials artist breakdown showing burnt timber modelling, vertex painting, shader setup, and set dressing.
    
- **[_Ghost of Tsushima_](https://www.artstation.com/artwork/q9o6Oy)** **[— Kin (Ravaged Village) — Romain Jouandeau (ArtStation)](https://www.artstation.com/artwork/q9o6Oy)** → Official concept art of a Japanese village ravaged by fire with lingering embers—useful for both your hamlet and your distant burning-village vista.
    
- **[_Ghost of Tsushima_](https://www.artstation.com/artwork/KrzJyR)** **[— Yarikawa Concept (ArtStation)](https://www.artstation.com/artwork/KrzJyR)** → Official concept art showing a fortified Japanese settlement under siege.
    
- **[_Hirata Estate_](https://www.artstation.com/artwork/WK9wO2)****[, Bamboo Thicket —](https://www.artstation.com/artwork/WK9wO2)** **[_Sekiro_](https://www.artstation.com/artwork/WK9wO2)** **[Recreation WIP (ArtStation)](https://www.artstation.com/artwork/WK9wO2)** → Fan 3D recreation based on _Sekiro_ reference captures.
    

---

### 🏰 F. Castles, Watchtowers & Bridges

- **[_Dark Souls III_](https://www.artstation.com/artwork/5akN1)** **[— Senior Environment Artist Showcase (ArtStation)](https://www.artstation.com/artwork/5akN1)** → Production environment artwork straight from _Dark Souls III_.
    
- **[_Dark Souls III_](https://jesserogers.artstation.com/projects/ye8YO)** **[— Irithyll Modular Kit & Reference (ArtStation)](https://jesserogers.artstation.com/projects/ye8YO)** → Modular fences, lamps, stairs, and in-game reference screenshots from Irithyll.
    
- **[_Sekiro_](https://www.artstation.com/artwork/W2naoQ)** **[— Ashina Castle Artwork (ArtStation)](https://www.artstation.com/artwork/W2naoQ)** → Concept/background study of Ashina Castle's tiered silhouette.
    
- **[_Sekiro_](https://www.artstation.com/artwork/rlW8Q6)** **[— Ashina Castle 3D Study (ArtStation)](https://www.artstation.com/artwork/rlW8Q6)** → Fan study built in Blender and Photoshop.
    

---

### 🌾 Bonus: Steppe Plains & Colour-Zoning Reference

- **[_Ghost of Tsushima_](https://www.artstation.com/artwork/ZGl95G)** **[— Toyotama Fields — Ian Jun Wei Chiew (ArtStation)](https://www.artstation.com/artwork/ZGl95G)** → Official concept art for broad, open Japanese fields and sightline pacing.
    
- **[_Elden Ring_](https://www.artstation.com/retrostyle-games1/blog/642eA/elden-ring-concept-art-inside-fromsoftware-s-visual-pipeline)** **[Visual Pipeline Blog (ArtStation)](https://www.artstation.com/retrostyle-games1/blog/642eA/elden-ring-concept-art-inside-fromsoftware-s-visual-pipeline)** → Short breakdown of how _Elden Ring_ assigns restrained colour spectra per region (warm amber-green in Limgrave vs. desaturated blue-grey in Liurnia).
    

---

### 🖌️ Texture Brushes, Blending & `Terrain3D` Visual Guides

One practical catch spotted against your checklist: `region_1_master_build_checklist.md` relies mainly on low-opacity `Paint Texture` passes and forcing `Alpha = 1.0`, whereas the official `Terrain3D` workflow pairs **four separate tools** to stop dirt-to-grass-to-rock transitions looking airbrushed.

  

🎨 `channel-packed height blending`: _storing a greyscale height map inside the albedo texture's alpha channel so dirt settles realistically into deep rock cracks first instead of cross-fading smoothly like Photoshop layers._

  

- **[`Terrain3D`](https://terrain3d.readthedocs.io/en/latest/docs/texture_painting.html)** **[Official — Texturing & Spray Brush Docs](https://terrain3d.readthedocs.io/en/latest/docs/texture_painting.html)** → Walks through painting large bases with `Paint Texture`, feathering edges by alternating `Spray Texture` back and forth between grass and dirt, combining manual path painting with `Autoshader`, darkening contours with `Paint Color` (multiplicative tinting), and brushing glossy shoreline mud using `Painting Wetness` (e.g., `-30%` roughness) right over the autoshader.
    
- **[`Terrain3D`](https://terrain3d.readthedocs.io/en/stable/docs/texture_prep.html)** **[Official — Preparing & Channel-Packing Textures](https://terrain3d.readthedocs.io/en/stable/docs/texture_prep.html)** → Explains `Terrain3D`'s built-in `Pack Textures` menu for packing `RGB: Albedo, A: Height` and `RGB: NormalGL, A: Roughness` (including AO) so height blending actually fires.
    
- **[Landscape Textures Breakdown — ArtStation Blog](https://www.artstation.com/blogs/jadenchhatralia/DV4ja/landscape-textures-10)** → Step-by-step look at layering stone/twig normals and building dirt-to-grass blending masks.
    
- **[Open-World Terrain Layers Deep-Dive — ArtStation Blog](https://www.artstation.com/blogs/anna-lofberg/wBr2A/a-deep-dive-into-stylized-open-world-game-environment-creation)** → Visual example of combining grass variations, path, dirt, and cliff rock across 8 terrain layers.
    
- **[Verdant Realms Environment Breakdown — Games Artist](https://gamesartist.co.uk/verdant-realms/)** → Demonstrates material blending (moss/ground onto rock) and scattering foliage and small stones over terrain seams.
    
- **[Four Games —](http://www.youtube.com/watch?v=ejlD8cM9kk4)** **[_Terrain 3D for Beginners_](http://www.youtube.com/watch?v=ejlD8cM9kk4)** **[(YouTube, 11 min)](http://www.youtube.com/watch?v=ejlD8cM9kk4)** & **[Ragdev —](http://www.youtube.com/watch?v=i_IHnmf0pkk)** **[_3D Terrain in Godot 4_](http://www.youtube.com/watch?v=i_IHnmf0pkk)** **[(YouTube, 8 min)](http://www.youtube.com/watch?v=i_IHnmf0pkk)** → Short live demonstrations of `Terrain3D` sculpting and brush painting inside Godot 4 using ambientCG assets.
    

---

### 🔍 Fast Google Image Search Queries (For Your Own PureRef Drag-and-Drop)

If you want raw image walls to drag straight into PureRef without opening articles, paste these verbatim into Google Images:

  

- `"Ghost of Tsushima" waterfall cliff rock terrain environment art`
    
- `"Sekiro" "Ashina Outskirts" OR "Sunken Valley" vista screenshot`
    
- `"Bloodborne" "Hemwick Charnel Lane" muddy path screenshot`
    
- `"Dark Souls 3" "Undead Settlement" village rooftops screenshot`
    
- `"Terrain3D" godot "spray texture" OR "height blend" grass dirt`
    

If you want visual target images right here in chat, say the word and I can generate compact **1K concept/reference diagrams** (for example, a top-down dirt-to-rock `Spray Texture` brush diagram or a mood frame for your valley village). Otherwise, I can fold these verified links directly into `region_1_master_build_checklist.md` for you.