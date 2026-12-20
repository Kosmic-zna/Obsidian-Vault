# 🏀 Projectile Roll & Damped Bounce

## ⚙️ Coupled Motion & Energy Decay

- ⤷ **Horizontal vs Vertical Independence**: Once the ball clears the edge of the box, horizontal velocity stays approximately constant ($v_x \approx v_0$, neglecting air resistance), whilst gravity accelerates the ball downward at $g \approx 9.81\text{ m/s}^2$, producing a ==parabolic trajectory==. ^rule-independence
  - ↳ **Damped Rebound**: At every floor impact, part of the ball's kinetic energy dissipates as heat, sound, and brief deformation, so each subsequent peak drops according to the [[#^def-restitution|coefficient of restitution]] ($e \approx 0.78$ in the animation above).

📊 `coefficient of restitution`: *ratio of rebound speed to impact speed ($0 \le e \le 1$), quantifying how much velocity survives a collision* ^def-restitution

$$h_k = e^{2k} h_0$$
^formula-bounce-height

- ⤷ **Reading the Animation**: Because gravitational potential energy scales directly with height ($E_p = mgh$), the [[#^formula-bounce-height|bounce height formula]] ($h_k = e^{2k} h_0$) means each bounce retains roughly $e^2 \approx 61\%$ of the preceding peak's mechanical energy (`100% → 61% → 37% → 23%`).

> [!tip] 💡 Intuition & Mental Model
> Think of the ball's motion like two separate stopwatches running simultaneously: horizontally, it glides forward like a puck on smooth ice; vertically, it drops and rebounds like a ball thrown straight down on the spot. Overlaying those independent motions yields the ==shrinking string of arcs== shown above.

*Paste the playable `motion` block above directly at root level here inside Obsidian (outside any callout box).*

```motion
# Ball Roll and Bounce
theme dark | bg grid | transition slide | ratio 16:9

scene "Roll, Drop, and Bounce"
  box ledge "Box" @(20,58) #64748b sub:"h = 1.2 m"
  pill floor "Floor" @(58,82) #334155
  circle ball "Ball" @(13,40) #f97316
  bar energy "Energy %" 100 @(82,18) #22c55e
  counter bounces "Bounces" 0 3 @(82,36) #f59e0b

  say "At rest on the box with ==full energy==."
    ball show ease:spring dur:0.4s | ball glow #f97316 | callout "Full Energy" #22c55e
  say "Rolls right at steady horizontal speed."
    ball move @(31,40) ease:linear dur:0.7s | ball rotate 180 dur:0.7s
  say "Clears the edge; ==gravity bends the path==."
    ball move @(42,54) ease:smooth dur:0.35s | ball rotate 270 dur:0.35s
  say "Accelerates downward toward the floor."
    ball move @(50,74) ease:snap dur:0.35s | ball rotate 360 dur:0.35s
  say "Impact 1: ==rebounds at 61% energy==."
    fx ripple floor #f97316 | fx burst ball #fbbf24 | energy set 61 dur:0.35s | bounces count 1 | callout "−39% Energy" #f59e0b | ball move @(59,52) ease:smooth dur:0.45s
  say "Falls into a smaller second bounce."
    ball move @(67,74) ease:snap dur:0.35s | ball rotate 450 dur:0.35s
  say "Impact 2: damping shrinks the arc."
    fx ripple floor #fb923c | energy set 37 dur:0.3s | bounces count 2 | ball move @(75,61) ease:smooth dur:0.35s
  say "Drops into the third impact."
    ball move @(82,74) ease:snap dur:0.3s | ball rotate 540 dur:0.3s
  say "Final hop ==settles to rest==."
    fx ripple floor #fdba74 | energy set 23 dur:0.3s | bounces count 3 | ball move @(88,74) ease:bounce dur:0.45s | ball glow #22c55e | callout "At Rest" #22c55e
```


```motion
# Spacetime & Light-Clock Time Dilation
theme light | bg lines | transition slide | ratio 16:9

scene "1. The Fixed Speed Budget"
  pill budget "Total Speed = c" @(50,22) #1e293b
  bar bSpace "Space (% of c)" 0 @(28,48) #1d4ed8
  bar bTime "Time Rate (%)" 100 @(72,48) #dc2626
  note rule "Pythagorean circle: (v/c)² + rate² = 1" @(50,74) #475569

  say "At rest, ==100% of your motion== flows through time."
    budget pop | bSpace show ease:spring | bTime show ease:spring | tag bTime "MAX" #dc2626
  say "At 0.6c, time dips to ==80%, not 40%==."
    bSpace set 60 dur:0.7s | bTime set 80 dur:0.7s | rule pop | callout "Circle, not line!" #1d4ed8
  say "Push to 0.8c: clock ticks at 60% speed."
    bSpace set 80 dur:0.7s | bTime set 60 dur:0.7s | bTime pulse | tag bTime "0.6×" #b45309
  say "Photons spend 100% in space: ==time freezes==."
    bSpace set 100 dur:0.8s | bTime set 0 dur:0.8s | fx flash #fef3c7 | tag bTime "FROZEN" #dc2626

scene "2. The Light-Clock Proof (0.8c)" transition:fade
  pill m1t "Mirror" @(22,24) #334155
  pill m1b "Mirror" @(22,68) #334155
  circle ph1 "c" @(22,60) #d97706 icon:zap
  pill m2t "Mirror" @(52,24) #dc2626
  pill m2b "Mirror" @(52,68) #dc2626
  circle ph2 "c" @(52,60) #d97706 icon:zap

  say "Both clocks bounce light at the ==exact same speed c==."
    m1t show | m1b show | ph1 pop | m2t show | m2b show | ph2 pop
  say "Still clock hits top; moving photon trails on a ==longer diagonal==."
    ph1 move @(22,32) ease:linear dur:0.8s | m2t move @(65,24) ease:linear dur:0.8s | m2b move @(65,68) ease:linear dur:0.8s | ph2 move @(65,43) ease:linear dur:0.8s | tag m1t "HIT!" #1d4ed8
  say "Same c, longer path: moving clock runs ==1.67× slower==."
    ph1 move @(22,52) ease:linear dur:0.6s | m2t move @(74,24) ease:linear dur:0.6s | m2b move @(74,68) ease:linear dur:0.6s | ph2 move @(74,32) ease:linear dur:0.6s | fx ripple m2t #dc2626 | callout "Same c, longer path" #dc2626

scene "3. Why It Breaks Intuition" transition:zoom
  box alice "Alice (Earth)" @(22,42) #1d4ed8 sub:"inertial path"
  box bob "Bob (Ship)" @(78,42) #dc2626 sub:"v = 0.8c round trip"
  note sym "Cruising apart: each sees the other slow" @(50,74) #475569
  arrow alice->bob "sees slow" #1d4ed8 curved
  arrow bob->alice "sees slow" #dc2626 curved

  say "In constant motion, ==both see the other's clock lag==."
    alice show ease:spring | bob show ease:spring | alice->bob draw | bob->alice draw | sym fade
  say "The symmetry breaks when Bob ==fires thrusters to turn back==."
    bob shake | bob glow #dc2626 | callout "Frame switch!" #dc2626
  say "Ten Earth years pass; Bob ages only six."
    bob->alice hide | alice label "Alice (+10 yrs)" | bob label "Bob (+6 yrs)" | alice glow #1d4ed8 | fx burst bob #f59e0b
```

```motion
# Gravity & Curved Time
theme light | bg lines | transition fade | ratio 16:9

scene "1. The Accelerating Rocket"
  pill roof "Ceiling" @(50,22) #334155
  pill floor "Floor" @(50,74) #334155
  circle top "Top Clock" @(50,36) #1d4ed8
  circle bot "Floor Clock" @(50,60) #dc2626
  arrow bot->top "light" #d97706 straight
  note eq "Same as standing on Earth" @(82,48) #475569

  say "Inside a rocket thrusting up, ==weight feels identical to Earth==."
    roof slide up | floor slide up | top pop | bot pop | eq fade
  say "Floor fires a pulse; ==the ceiling flees upward==."
    bot->top draw | roof move @(50,18) ease:smooth dur:0.7s | top move @(50,32) ease:smooth dur:0.7s | floor move @(50,70) ease:smooth dur:0.7s | bot move @(50,56) ease:smooth dur:0.7s
  say "Waves stretch out: ==lower frequency arrives up top==."
    bot->top pulse | callout "Redshifted!" #dc2626
  say "Stretched arrivals mean the ==floor ticks slower== than the roof."
    tag bot "SLOWER" #dc2626 | tag top "FASTER" #1d4ed8 | eq label "Gravity bends time"

scene "2. Why Things Fall (Not Rubber Sheet)" transition:slide
  box head "Top Edge" @(26,30) #1d4ed8 sub:"farther from mass"
  box feet "Bottom Edge" @(26,64) #dc2626 sub:"closer to mass"
  bar bTop "Top Rate" 100 @(74,30) #1d4ed8
  bar bBot "Bottom Rate" 100 @(74,64) #dc2626
  note bend "Path steers toward slow time" @(52,47) #b45309

  say "Even at rest above Earth, an apple ==travels through time==."
    head show ease:spring | feet show ease:spring | bTop show | bBot show
  say "Closer to mass, bottom ticks ==slightly slower== (exaggerated)."
    bBot set 82 dur:0.7s | feet glow #dc2626 | tag head "FASTER" #1d4ed8 | tag feet "SLOWER" #dc2626
  say "This time-rate slope bends the ==future direction downward==."
    bend pop | head move @(30,36) ease:smooth dur:0.8s | feet move @(27,68) ease:smooth dur:0.8s | callout "Time Gradient" #b45309
  say "Falling is a straight path through ==unevenly ticking time==."
    focus head,feet,bend | bend pulse

scene "3. Everyday Proof: GPS Clocks" transition:zoom
  box sat "GPS Satellite" @(50,22) #1e293b sub:"high orbit, fast speed"
  bar grav "Gravity (+µs/day)" 0 @(26,56) #15803d
  bar spd "Speed (−µs/day)" 0 @(50,56) #dc2626
  counter net "Net Gain/Day" 0 45 @(76,56) #1d4ed8 prefix:"+" suffix:" µs"
  note drift "Uncorrected drift: ~11 km/day" @(50,78) #475569

  say "GPS orbits high and fast, so ==both effects compete==."
    sat pop | grav show | spd show | net show
  say "Weaker gravity speeds clocks by ==~45 µs per day==."
    grav set 45 dur:0.8s | net count 45 dur:0.8s | tag grav "+45 µs" #15803d
  say "Orbital speed slows clocks by ==~7 µs per day==."
    spd set 7 dur:0.6s | net count 38 dur:0.6s | tag spd "−7 µs" #dc2626 | callout "Net +38 µs/day" #1d4ed8
  say "Without relativity, positions drift ==~11 km every day==."
    drift pop | net pulse | fx burst net #1d4ed8

```


```motion
# Lesson 1/3: Setup & Solving v(t)
theme blueprint | bg grid | transition slide | ratio 16:9

scene "1. Problem & Drag Feedback"
  box pod "Pod (100 kg)" @(18,34) #38bdf8 icon:zap sub:"v0 = 40 m/s"
  box wall "Brake Zone" @(84,34) #64748b icon:shield sub:"F = −50v"
  arrow pod->wall "motion +" #38bdf8 straight
  bar drag "Brake (%)" 0 @(30,72) #f87171
  bar spd "Speed (%)" 100 @(70,72) #f59e0b

  say "Given: 100 kg pod enters a frictionless brake at ==40 m/s==."
    pod slide right ease:spring | wall fade | pod->wall draw | drag show | spd show
  say "Drag is F = −50v: it ==weakens as speed drops==."
    tag wall "SELF-WEAKENING" #f87171 | callout "F depends on v" #f87171
  say "At t = 0: 40 m/s triggers full ==−2000 N== (a = −20 m/s²)."
    drag set 100 dur:0.6s | spd set 100 dur:0.3s | pod glow #f87171
  say "At half speed (20 m/s, t ≈ 1.39 s), drag halves to −1000 N."
    pod move @(42,34) ease:smooth dur:0.7s | spd set 50 dur:0.7s | drag set 50 dur:0.7s | tag pod "20 m/s" #f59e0b
  say "At 10 m/s (t ≈ 2.77 s), drag drops to ==−500 N==."
    pod move @(54,34) ease:smooth dur:0.7s | spd set 25 dur:0.7s | drag set 25 dur:0.7s | tag pod "10 m/s" #f59e0b
  say "Because drag keeps changing, ordinary SUVAT fails; we need calculus."
    pod->wall pulse | callout "Use ODEs!" #38bdf8

scene "2. Setting Up & Separating the ODE" transition:fade
  code setup "math" @(34,48)
    F = m * a = m * (dv/dt)
    100 * (dv/dt) = -50 * v
    dv/dt = -0.5 * v
    k/m = 50/100 = 0.5 /s
    v > 0 -> safe to divide
    dv / v = -0.5 * dt
  note neg "Minus: drag fights +motion" @(78,28) #f87171
  note why "Group v left, t right" @(78,52) #38bdf8
  note cond "Dividing needs v != 0" @(78,76) #f59e0b

  say "Start from Newton's second law: rewrite acceleration as dv/dt."
    setup type dur:0.8s | setup hi 1
  say "Plug m = 100 and ==F = −50v== (minus because drag pulls backward)."
    setup hi 2 | neg pop ease:spring
  say "Divide both sides by 100 kg: k/m gives ==0.5 s⁻¹==."
    setup hi 3,4
  say "To integrate, we need all v terms with dv, and t with dt."
    why pop ease:spring | callout "Separate variables" #38bdf8
  say "Because the pod is moving (v > 0), dividing by v is legal."
    setup hi 5,6 | cond pop | setup glow #38bdf8

scene "3. Integrating & Isolating v(t)" transition:slide
  code solve "math" @(34,48)
    int(40..v) dv'/v' = int(0..t) -0.5 dt'
    ln(v) - ln(40) = -0.5*t
    ln(v / 40) = -0.5*t
    e^(ln(v/40)) = e^(-0.5*t)
    v(t) = 40 * e^(-0.5*t)
    tau = m/k = 2 s -> 36.8% left
    e^(-0.5*t) > 0 for all finite t
  pill ans "v(t) = 40·e^(−0.5t)" @(78,28) #22c55e
  note log "ln(a) − ln(b) = ln(a/b)" @(78,52) #38bdf8
  note fin "Never hits exact 0!" @(78,76) #f59e0b

  say "Integrate both sides: lower limit ==t = 0 pairs with v = 40==."
    solve type dur:0.8s | solve hi 1
  say "The integral of 1/v is ln(v); evaluate upper minus lower limit."
    solve hi 2 | log pop
  say "Merge the logs: subtracting logs divides their arguments."
    solve hi 3
  say "Exponentiate both sides (e^ undoes ln) to isolate ==v(t)==."
    solve hi 4,5 | ans pop ease:spring | callout "Part (a) Solved!" #22c55e
  say "Time constant τ = m/k = 2 s: every 2 s, speed drops to 36.8%."
    solve hi 6
  say "Part (a) answer: e^(−0.5t) stays positive forever—no finite stop."
    solve hi 7 | fin pop | ans glow #22c55e

```

```motion
# Can Optimisation 2/2: Solve, Prove & Check
theme dark | bg clean | transition slide | ratio 16:9

scene "1. Solving Slope A'(r) = 0"
  code eq3 "solve" @(34,48)
    4*pi*r - 108*pi / r^2 = 0
    4*pi*r = 108*pi / r^2
    4*r = 108 / r^2        (div pi)
    r = 27 / r^2           (div 4)
    r^3 = 27               (mul r^2)
    r = cbrt(27) = 3 cm
    h = 54 / (3^2) = 54 / 9 = 6 cm
    Diameter d = 2*r = 6 cm = h
  pill slope "Flat valley: slope = 0" @(78,24) #38bdf8
  pill rad "r = 3 cm" @(78,48) #4ade80
  pill sq "Square profile: h = d" @(78,72) #4ade80

  say "At the bottom of a U-curve, the tangent goes flat—so ==set A'(r) = 0==."
    eq3 type dur:0.7s | eq3 hi 1 | slope pop ease:spring
  say "Move the negative term across = so both sides stay positive."
    eq3 strike 1 | eq3 add 2
  say "Cancel π from both sides (legal because π ≠ 0)."
    eq3 strike 2 | eq3 add 3 | callout "π cancels!" #38bdf8
  say "Divide both sides by 4: 108 ÷ 4 drops cleanly to ==27==."
    eq3 strike 3 | eq3 add 4
  say "Multiply by r² (safe since r > 0) to clear the denominator: ==r³ = 27==."
    eq3 strike 4 | eq3 add 5
  say "Undo the cube with a cube root: 3³ = 27, giving ==r = 3 cm==."
    eq3 hi 6 | rad pop ease:spring | rad glow #4ade80
  say "Substitute r = 3 back into h = 54/r²: 54 ÷ 9 gives ==h = 6 cm==."
    eq3 hi 7
  say "Notice the hidden symmetry: diameter 2r = 6 cm = h — a ==square silhouette==."
    eq3 hi 8 | sq pop ease:spring | fx burst sq #4ade80

scene "2. Proving It's a Minimum (A'')" transition:fade
  code eq4 "verify" @(34,48)
    A'(r) = 4*pi*r - 108*pi*r^(-2)
    d/dr(4*pi*r) = 4*pi
    (-108)*(-2)*pi*r^(-2-1)
    = +216*pi*r^(-3) = +216*pi / r^3
    A''(r) = 4*pi + 216*pi / r^3
    A''(3) = 4*pi + 216*pi/27 = 12*pi
    r > 0  =>  A''(r) > 0  (GLOBAL MIN)
  pill trap "−108 × −2 = +216" @(78,28) #f87171
  pill cup "Concave UP (U-shape)" @(78,52) #4ade80
  pill area "Min A = 54π cm²" @(78,74) #4ade80

  say "Never trust A' = 0 alone—it could be a peak. ==Take the second derivative A''==."
    eq4 type dur:0.7s | eq4 hi 1
  say "First term: the slope of 4πr is simply the constant 4π."
    eq4 hi 2
  say "Sign trap: dropping −2 onto −108 multiplies ==two negatives into +216==."
    eq4 hi 3,4 | trap pop ease:spring | callout "Minus × minus = +" #f87171
  say "Subtract 1 from exponent −2 to get r⁻³, which slides back under as r³."
    eq4 add 5
  say "At r = 3, 216 ÷ 27 = 8, so A''(3) = 4π + 8π = ==12π > 0== (always concave up)."
    eq4 hi 6,7 | cup pop ease:spring | cup glow #4ade80
  say "Plug r = 3, h = 6 into A: 18π + 36π = ==54π cm² (~169.6 cm²)==."
    area pop ease:spring | fx confetti area #4ade80

scene "3. Comparison & Boundary Check" transition:zoom
  pill win "Optimal: r = 3 cm, h = 6 cm (h = d)" @(50,18) #4ade80
  bar bTall "Tall 110π" 100 @(22,52) #f87171
  bar bFlat "Flat 90π" 82 @(50,52) #f87171
  bar bOpt "Optimal 54π" 49 @(78,52) #4ade80
  note real "Real cans are taller: thick rims cost more & hands grip narrower tubes" @(50,80) #94a3b8

  say "Compare against the opening guesses: ==optimal beats both dramatically==."
    bTall show | bFlat show | bOpt show | win pop ease:spring
  say "Tall (r = 1) wastes 110π cm² — ==over double== the optimal sheet metal."
    tag bTall "2.04×" #f87171 | bTall pulse
  say "Flat (r = 6) wastes 90π cm² — still ==67% more metal== than optimal."
    tag bFlat "1.67×" #f87171 | bFlat pulse
  say "Optimal hits 54π cm² where ==wall area (36π) is exactly double lid area (18π)==."
    tag bOpt "MIN 1×" #4ade80 | bOpt glow #4ade80 | callout "h = d wins!" #4ade80
  say "Real-world caveat: soda cans run taller because ==seamed lids cost extra per cm²==."
    real fade | focus bOpt,real
```

```motion
# 2.5D Table Tennis: Pro Rally
theme modern-dark | backdrop clear-black | stroke clean | light 315 | coords px | ratio 16:9

scene "High-Level Rally"
  # 2.5D perspective table (far edge slightly narrower than near edge)
  def table_top
    poly surface -50,-22 50,-22 44,22 -44,22 #1e40af stroke
    line edge_top -50,-22 to:50,-22 #f8fafc sw:2
    line edge_bot -44,22 to:44,22 #f8fafc sw:2
    line edge_l -50,-22 to:-44,22 #f8fafc sw:2
    line edge_r 50,-22 to:44,22 #f8fafc sw:2
    line center_l -47,0 to:47,0 #cbd5e1 sw:1 dashed
  def player_left
    circle head 0,-34 r:14 #38bdf8
    pill body 0,0 w:26 h:46 #0284c7
    line arm 10,-12 to:26,-20 #38bdf8 sw:5
    ellipse paddle 30,-22 rx:8 w:12 h:18 #ef4444
  def player_right
    circle head 0,-34 r:14 #fb923c
    pill body 0,0 w:26 h:46 #ea580c
    line arm -10,-12 to:-26,-20 #fb923c sw:5
    ellipse paddle -30,-22 rx:8 w:12 h:18 #22c55e

  # Table legs & 2.5D slab
  rect slab_front @(800,566) w:686 h:14 #0f172a
  rect leg_fl @(490,625) w:18 h:115 #334155
  rect leg_fr @(1110,625) w:18 h:115 #334155
  rect leg_bl @(540,595) w:14 h:85 #1e293b
  rect leg_br @(1060,595) w:14 h:85 #1e293b
  shape table use:table_top @(800,515) w:780 h:220

  # Net drawn across the centre in perspective
  line net_top @(800,382) to:@(800,552) #e2e8f0 sw:3
  line net_mesh1 @(800,398) to:@(800,536) #94a3b8 sw:1 dashed
  circle net_post_b @(800,382) r:5 #cbd5e1
  circle net_post_f @(800,552) r:5 #cbd5e1

  # Players standing at opposite ends
  shape p1 use:player_left @(310,435) w:120 h:160
  shape p2 use:player_right @(1290,435) w:120 h:160

  # Ball
  circle ball @(365,390) r:10 #facc15

  # Scoreboard & rally counter
  text title "2.5D Table Tennis — **Pro Rally**" @(800,72) size:34 #f8fafc
  text rally_lbl "Rally: **0**" @(800,122) size:24 #facc15

  # Pre-defined ball flight paths (hidden guides for crisp arcs)
  path s1 @(365,390) @(620,335) @(960,485) @(1235,380) hidden
  path s2 @(1235,380) @(980,315) @(620,490) @(355,395) hidden
  path s3 @(355,395) @(610,320) @(990,495) @(1255,365) hidden
  path s4 @(1255,365) @(970,295) @(590,485) @(335,410) hidden
  path smash1 @(335,410) @(650,275) @(1080,505) @(1365,445) hidden
  path lob1 @(1365,445) @(1020,195) @(580,475) @(315,355) hidden
  path smash2 @(315,355) @(680,250) @(1110,500) @(1420,460) hidden

  # --- Shot 1: Serve ---
  at 0s: p1 pop | p2 pop | table pop
  caption "A tight **2.5D perspective** sets the depth of the table." at:0s dur:2.8s
  narrate "Watching from just above the side gives us the full table depth as the rally heats up." at:0s dur:3.2s
  at 0.4s: p1 move @(340,430) dur:0.25s | p1.arm rotate 22 dur:0.2s | ball follow s1 dur:0.9s ease:linear trail | rally_lbl label "Rally: **1**"
  +0.9s: fx burst @(960,485) #38bdf8 | p2 move @(1260,430) dur:0.25s | p2.arm rotate -26 dur:0.2s

  # --- Shot 2: Fast Counter ---
  at 1.3s: ball follow s2 dur:0.85s ease:linear trail | rally_lbl label "Rally: **2**"
  +0.85s: fx burst @(620,490) #fb923c | p1 move @(315,438) dur:0.22s | p1.arm rotate -18 dur:0.2s

  # --- Shot 3: Wide Crosscourt ---
  at 2.15s: ball follow s3 dur:0.8s ease:linear trail | rally_lbl label "Rally: **3**"
  +0.8s: fx burst @(990,495) #38bdf8 | p2 move @(1295,418) dur:0.22s | p2.arm rotate 24 dur:0.2s

  # --- Shot 4: Backhand Push ---
  at 2.95s: ball follow s4 dur:0.85s ease:linear trail | rally_lbl label "Rally: **4**"
  +0.85s: fx burst @(590,485) #fb923c | p1 move @(295,442) dur:0.2s

  # --- Shot 5: First Smash! ---
  at 3.8s: p1.arm rotate 45 dur:0.15s | fx flash #facc15 | ball follow smash1 dur:0.55s ease:linear trail | rally_lbl label "Rally: **5** — ==SMASH!=="
  caption "First **smash** drives the ball sharply onto the back edge!" at:3.8s dur:2.4s
  narrate "Player one winds up and rips a flat smash deep into the corner." at:3.8s dur:2.6s
  +0.55s: fx burst @(1080,505) #facc15 | p2 move @(1355,465) dur:0.2s | p2.arm rotate -40 dur:0.18s

  # --- Shot 6: Desperate High Lob ---
  at 4.35s: ball follow lob1 dur:1.25s ease:linear trail | rally_lbl label "Rally: **6** — Lob Defence"
  caption "A high **defensive lob** buys precious recovery time." at:4.4s dur:2.2s
  narrate "Barely reaching it, player two sends a soaring lob back over the net." at:4.4s dur:2.6s
  +1.25s: fx burst @(580,475) #22c55e | p1 move @(290,395) dur:0.25s | p1.arm rotate -35 dur:0.2s

  # --- Shot 7: Winning Overhead Smash ---
  at 5.6s: p1.arm rotate 55 dur:0.12s | fx flash #ef4444 | ball follow smash2 dur:0.48s ease:linear trail | rally_lbl label "Rally: **7** — ==WINNER!=="
  +0.48s: fx burst @(1110,500) #ef4444 | fx confetti @(1380,460) #facc15 | p2 shake
  caption "==Unreturnable smash== ends the seven-shot rally!" at:5.8s dur:3.0s
  narrate "No chance on that one. A brutal overhead smash closes out the rally." at:5.8s dur:3.0s
```