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



```motion
# Quantum Mechanics — In Plain English
theme kurzgesagt | backdrop deep-space | stroke clean | grade kurzgesagt | hud off | music wonder | ambient space | light 315 | coords px | ratio 16:9

// === Bespoke Hero Art (Split-Layer Baked) ===
def marble_ball
  circle sphere 0,0 r:42 #fb7185 grad:#fda4af->#9f1239 gloss
  circle rim 0,0 r:44 fill:none border:#fda4af op:0.25
end

def bridge_peg
  rect base 0,34 w:44 h:14 #64748b grad:#94a3b8->#334155
  rect post 0,0 w:22 h:66 #cbd5e1 grad:#f8fafc->#64748b gloss
  circle cap 0,-34 r:12 #facc15 grad:#fef08a->#ca8a04 gloss
end

def emitter_gun
  rect body -12,0 w:56 h:44 #334155 grad:#64748b->#1e293b gloss
  rect coil -12,0 w:8 h:48 #38bdf8 repeat:3x1 dx:14 dy:0
  rect barrel 24,0 w:28 h:20 #94a3b8 grad:#e2e8f0->#475569
  circle tip 38,0 r:8 #67e8f9 grad:#e0f2fe->#0284c7 gloss
end

def obs_eye
  path rim "M-48,0 Q0,-42 48,0 Q0,42 -48,0 Z" #1e293b
  path lid "M-42,0 Q0,-34 42,0 Q0,34 -42,0 Z" #f8fafc grad:#ffffff->#cbd5e1
  group iris pivot:(0,0)
    circle outer_i 0,0 r:19 #38bdf8 grad:#7dd3fc->#0369a1
    circle pupil 0,0 r:9 #0f172a
    circle glint -4,-4 r:4 #f8fafc
  end
end

def crystal_src
  path body "M0,-44 L30,0 L0,44 L-30,0 Z" #a855f7 grad:#e9d5ff->#6b21a8 gloss
  path facet1 "M0,-44 L30,0 L0,0 Z" #c084fc op:0.65
  path facet2 "M0,44 L-30,0 L0,0 Z" #7e22ce op:0.65
end

def ent_orb
  circle halo 0,0 r:42 #38bdf8 op:0.22
  circle core 0,0 r:26 #38bdf8 grad:#bae6fd->#0284c7 gloss
  group sat_ring pivot:(0,0)
    circle d1 0,-38 r:5 #facc15
    circle d2 38,0 r:5 #facc15
    circle d3 0,38 r:5 #facc15
    circle d4 -38,0 r:5 #facc15
  end
end

def atom_mini
  circle halo 0,0 r:44 #38bdf8 op:0.14
  circle nuc 0,0 r:12 #fb7185 grad:#fda4af->#be123c gloss
  group e_ring pivot:(0,0)
    circle e_a 34,0 r:6 #67e8f9
    circle e_b -34,0 r:6 #67e8f9
  end
end

// =========================================================================
// SCENE 1 — HOOK: MARBLES vs A PLUCKED STRING
// =========================================================================
scene "Not Tiny Marbles"
  field bg_s1 stars @(800,450) w:1600 h:900 #cbd5e1 count:32 speed:0.25 layer:bg
  rays rays1 @(1175,410) r:340 count:12 #38bdf8 spin:7 op:0.12 layer:bg blur:3

  kinetic k_hook "NOT TINY MARBLES" @(800,98) size:62 #facc15
  text k_sub "The whole quantum rulebook behaves more like a **plucked string**." @(800,156) size:24 #cbd5e1 op:0

  // Left: Everyday Marble (Classical picture)
  text l1_hd "**EVERYDAY WORLD**" @(415,245) size:25 #fb7185
  line ramp1 @(185,505) to:@(645,505) #64748b sw:5
  shape m1 use:marble_ball @(220,463) w:78 h:78 shadow layer:mid z:6
  text l1_cap "Solid ball rolls smoothly\nanywhere along the ramp.\nExact spot & exact speed." @(415,610) size:21 #cbd5e1 maxw:440 op:0

  // Divider
  line div1 @(800,220) to:@(800,680) #334155 sw:2 dashed

  // Right: Quantum Plucked String (Single analogy anchor)
  text r1_hd "**TINY QUANTUM WORLD**" @(1185,245) size:25 #38bdf8
  shape peg1_l use:bridge_peg @(935,455) w:48 h:110 shadow layer:mid z:6
  shape peg1_r use:bridge_peg @(1435,455) w:48 h:110 shadow layer:mid z:6
  sim_wave str_hook @(1185,430) w:490 h:140 mode:standing f1:2 f2:2 phase:0 #38bdf8 #67e8f9
  text r1_cap "Ripples across the whole string —\nonly **allowed notes** fit between pegs,\nand it snaps to a dot when caught." @(1185,610) size:21 #e2e8f0 maxw:480 op:0

  text s1_bot "One string analogy unlocks four big rules — let's pluck through them." @(800,725) size:22 #facc15 op:0

  beat "Forget sci-fi jargon for a moment. Everyone imagines atoms and electrons as microscopic marbles bouncing around — until that picture breaks completely."
    @0%:   k_hook pop ease:spring | l1_hd pop | ramp1 draw dur:0.6s | m1 pop ease:spring
    @45%:  m1 move @(605,463) dur:1.6s ease:smooth | l1_cap pop | sfx pop

  beat "Down at the smallest scales, nature acts much more like a plucked string pinned between two pegs — rippling across space with only certain patterns allowed."
    @0%:   div1 draw dur:0.4s | r1_hd pop | peg1_l pop ease:spring | peg1_r pop ease:spring | str_hook pop
    @35%:  k_sub pop | r1_cap pop | sfx chime

  beat "Keep this single string in mind. It explains almost everything strange about quantum mechanics — and we'll flag the one spot where it stops matching."
    @0%:   s1_bot pop | fx burst str_hook #38bdf8

// =========================================================================
// SCENE 2 — RULE 1: QUANTISATION (ALLOWED NOTES & ATOMIC SHELLS)
// =========================================================================
scene "Rule 1: Only Certain Notes Fit" transition:slide
  var n = 1
  slider n "Try harmonic number n (1 to 3)" 1..3 step:1

  field bg_s2 stars @(800,450) w:1600 h:900 #cbd5e1 count:26 speed:0.2 layer:bg

  text s2_hd "**RULE 1: QUANTISATION — FIXED CHUNKS**" @(800,52) size:34 #f8fafc
  line s2_ul @(320,80) to:@(1280,80) #38bdf8 sw:2.5

  // Left: Pinned String showing n=1, n=2, n=3 vs broken n=1.5!
  shape peg2_l use:bridge_peg @(155,340) w:48 h:110 shadow layer:mid z:8
  shape peg2_r use:bridge_peg @(735,340) w:48 h:110 shadow layer:mid z:8

  sim_wave sw_n1 @(445,315) w:570 h:170 mode:standing f1:1 f2:1 phase:0 #4ade80 #4ade80
  sim_wave sw_n2 @(445,315) w:570 h:170 mode:standing f1:2 f2:2 phase:0 #38bdf8 #38bdf8 op:0
  sim_wave sw_n3 @(445,315) w:570 h:170 mode:standing f1:3 f2:3 phase:0 #facc15 #facc15 op:0

  // Illegal fractional wave (misses the right peg!)
  path bad_wave @(160,315) @(255,235) @(350,315) @(445,395) @(540,315) @(635,235) @(730,270) smooth w:5 #fb7185 dashed op:0
  text bad_lbl "**n = 1.5** → Misses the peg! (NOT allowed)" @(445,455) size:21 #fb7185 op:0

  text sw_lbl "Whole-number humps: **n = {n:.0f}**   |   Energy ≈ **{n*n:.0f} × E₁**" @(445,515) size:23 #f8fafc
  text sw_why "A 'quantum' simply means a ==discrete step==,\njust like musical notes instead of a smooth siren." @(445,595) size:21 #cbd5e1 maxw:580 op:0

  // Divider
  line div2 @(815,125) to:@(815,695) #334155 sw:2 dashed

  // Right: Why atoms don't collapse (Electron hops between whole-number shells!)
  text r2_hd "**INSIDE AN ATOM**" @(1210,145) size:25 #facc15
  shape a_core use:atom_mini @(1210,365) w:92 h:92 layer:mid z:6
  ring sh_1 @(1210,365) w:170 h:170 #4ade80 sw:2.5 layer:mid
  ring sh_2 @(1210,365) w:280 h:280 #38bdf8 sw:2.5 dashed layer:mid
  ring sh_3 @(1210,365) w:390 h:390 #facc15 sw:2.5 dashed layer:mid
  circle el_hop @(1295,365) r:11 #67e8f9 aura:#38bdf8 layer:fg z:12
  circle photon @(1295,365) r:9 #fde047 aura:#facc15 layer:fg z:13 op:0

  text l_s1 "n = 1" @(1312,424) size:17 #4ade80
  text l_s2 "n = 2" @(1368,452) size:17 #38bdf8
  text l_s3 "n = 3" @(1422,482) size:17 #facc15

  board b_quant @(1210,636) w:580 h:145 align-eq
    Harmonic:  n = {n:.0f}  (whole numbers only)
    Energy step:  E = n^2 · E_1 = {n*n:.0f} · E_1

  text s2_bot "Same pin rule stops electrons spiralling into the nucleus." @(800,740) size:20 #94a3b8 op:0

  beat "First rule: quantisation. Pin a string at both ends and it can ring with one hump, two humps, or three — clean whole numbers."
    @0%:   s2_hd draw dur:0.5s | s2_ul draw dur:0.4s | peg2_l pop | peg2_r pop | sw_n1 pop | sw_lbl pop
    @42%:  sw_n1 fade 0 dur:0.25s | sw_n2 fade 1 dur:0.35s | n animate 2 dur:0.3s | sfx pop
    @74%:  sw_n2 fade 0 dur:0.25s | sw_n3 fade 1 dur:0.35s | n animate 3 dur:0.3s | sfx pop

  beat "Try fitting one and a half humps between those pegs. The wave slams into the right peg off-centre and cancels itself out — nature forbids fractional notes."
    @0%:   sw_n3 fade 0 dur:0.25s | bad_wave draw dur:0.9s | bad_lbl pop | sfx impact weight:light
    @58%:  sw_why pop

  beat "An electron trapped around a nucleus follows the same logic. It can only settle on whole-number shells, jumping between them by absorbing or spitting out a packet of light."
    @0%:   bad_wave fade 0 dur:0.25s | bad_lbl fade 0 dur:0.25s | sw_n2 fade 1 dur:0.35s | n animate 2 dur:0.2s
    @15%:  div2 draw dur:0.3s | r2_hd pop | a_core pop | sh_1 draw dur:0.4s | sh_2 draw dur:0.4s | sh_3 draw dur:0.4s | l_s1 pop | l_s2 pop | l_s3 pop | el_hop pop
    @50%:  el_hop move @(1350,365) dur:0.45s ease:snap | b_quant write 1 dur:0.7s | b_quant write 2 dur:0.7s
    @76%:  el_hop move @(1295,365) dur:0.4s ease:snap | photon show | photon move @(1520,250) dur:0.9s ease:out | fx burst el_hop #fde047 | s2_bot pop | sfx chime

  quiz "Why can't an electron rest halfway between shell n = 1 and shell n = 2 inside an atom?" explain:"Just like a pinned string refuses 1.5 humps, an electron's wave must wrap neatly into whole numbers to stay stable."
    A: Because the nucleus repels it away
    B*: Only whole-number wave patterns fit without cancelling out
    C: Because light pushes it back into shell 1

// =========================================================================
// SCENE 3 — RULE 2: DOUBLE SLIT (WAVE IN FLIGHT, DOT ON LANDING)
// =========================================================================
scene "Rule 2: Ripples Travel, Dots Land" transition:slide
  field bg_s3 stars @(800,450) w:1600 h:900 #cbd5e1 count:26 speed:0.2 layer:bg

  text s3_hd "**RULE 2: WAVE IN FLIGHT, DOT ON LANDING**" @(800,52) size:34 #f8fafc
  line s3_ul @(320,80) to:@(1280,80) #facc15 sw:2.5

  // Electron Launcher
  shape gun use:emitter_gun @(190,410) w:140 h:105 shadow layer:mid z:8
  text gun_lbl "Single-Electron\nLauncher" @(190,505) size:19 #cbd5e1

  // Two-Slit Metallic Wall (Exact Openings at y=345 and y=475!)
  rect bar_top @(580,245) w:28 h:160 #64748b grad:#94a3b8->#334155 layer:mid z:7
  rect bar_mid @(580,410) w:28 h:90 #64748b grad:#94a3b8->#334155 layer:mid z:7
  rect bar_bot @(580,575) w:28 h:160 #64748b grad:#94a3b8->#334155 layer:mid z:7
  text slit_lbl "Two tiny slits" @(580,690) size:19 #cbd5e1

  // Detector Screen Wall
  rect scr_wall @(1150,410) w:22 h:490 #1e293b border:#475569 layer:mid z:7
  text scr_lbl "Detector Screen" @(1150,690) size:19 #cbd5e1

  // Expected classical 2 stripes (behind slits at y=345 & y=475)
  rect cl_top @(1195,345) w:68 h:34 #fb7185 op:0
  rect cl_bot @(1195,475) w:68 h:34 #fb7185 op:0
  text cl_lbl "Marble guess:\n**2 stripes**" @(1365,410) size:21 #fb7185 maxw:180 op:0

  // Quantum Ripple Rings emanating simultaneously from BOTH slits
  ring r_t1 @(594,345) w:120 h:120 #38bdf8 sw:2.5 op:0
  ring r_t2 @(594,345) w:260 h:260 #38bdf8 sw:2 op:0
  ring r_b1 @(594,475) w:120 h:120 #67e8f9 sw:2.5 op:0
  ring r_b2 @(594,475) w:260 h:260 #67e8f9 sw:2 op:0

  // Actual Quantum Interference Pattern (striped bright & dark bars!)
  rect q_b1 @(1192,225) w:54 h:22 #38bdf8 op:0
  rect q_b2 @(1206,315) w:82 h:30 #67e8f9 op:0
  rect q_b3 @(1226,410) w:122 h:42 #facc15 op:0
  rect q_b4 @(1206,505) w:82 h:30 #67e8f9 op:0
  rect q_b5 @(1192,595) w:54 h:22 #38bdf8 op:0
  text q_lbl "Actual result:\n**Interference\nstripes!**" @(1410,410) size:21 #facc15 maxw:180 op:0

  // Single fired dots (showing crisp arrivals one at a time!)
  circle dot1 @(242,410) r:8 #67e8f9 aura:#38bdf8 layer:fg z:12 op:0
  circle dot2 @(242,410) r:8 #facc15 aura:#facc15 layer:fg z:12 op:0
  circle dot3 @(242,410) r:8 #67e8f9 aura:#38bdf8 layer:fg z:12 op:0

  // Observer eye that sneaks up to peek at the top slit!
  shape eye1 use:obs_eye @(594,142) w:110 h:78 shadow layer:fg z:14 op:0
  text eye_lbl "Peek at which slit?\nStripes vanish → **2 blobs!**" @(875,142) size:21 #fb7185 maxw:380 op:0

  text s3_take "Each electron travels like a **spreading ripple** — yet lands as ==one dot==." @(800,740) size:21 #e2e8f0 op:0

  beat "Now fire tiny electrons one by one through two narrow slits. If they were solid marbles, you'd expect two plain stripes straight behind the openings."
    @0%:   s3_hd draw dur:0.5s | s3_ul draw dur:0.4s | gun pop ease:spring | gun_lbl pop | bar_top pop | bar_mid pop | bar_bot pop | slit_lbl pop | scr_wall pop | scr_lbl pop
    @45%:  dot1 show | dot1 move @(1142,345) dur:0.9s ease:linear | dot2 show | dot2 move @(1142,475) dur:0.9s delay:0.35s ease:linear
    @75%:  cl_top fade 0.85 dur:0.4s | cl_bot fade 0.85 dur:0.4s | cl_lbl pop | sfx pop

  beat "Watch what really happens when nobody peeks. Each single electron spreads like a ripple through both slits at once, overlapping like waves in a tray."
    @0%:   cl_top fade 0 dur:0.3s | cl_bot fade 0 dur:0.3s | cl_lbl fade 0 dur:0.3s | dot1 fade 0 dur:0.2s | dot2 fade 0 dur:0.2s
    @22%:  r_t1 fade 0.75 dur:0.4s | r_b1 fade 0.75 dur:0.4s | r_t1 scale 3.6 dur:1.6s ease:out | r_b1 scale 3.6 dur:1.6s ease:out | sfx swell
    @48%:  r_t2 fade 0.65 dur:0.4s | r_b2 fade 0.65 dur:0.4s | r_t2 scale 2.8 dur:1.6s ease:out | r_b2 scale 2.8 dur:1.6s ease:out

  beat "Where peaks overlap, bright stripes build up — even though each electron still lands on the screen as one tiny dot at a time."
    @0%:   dot3 show | dot3 move @(1142,410) dur:0.85s ease:linear | fx burst @(1142,410) #facc15
    @35%:  q_b1 fade 0.7 dur:0.4s | q_b2 fade 0.85 dur:0.4s | q_b3 fade 0.95 dur:0.4s | q_b4 fade 0.85 dur:0.4s | q_b5 fade 0.7 dur:0.4s | q_lbl pop | s3_take pop | sfx chime

  beat "Here is the catch: place a detector right beside the slits to peek which opening it took, and the wave pattern vanishes — snapping straight back to two ordinary stripes."
    @0%:   eye1 pop ease:spring | eye1.iris scale 1.15 dur:0.4s | eye_lbl pop | sfx impact weight:light
    @45%:  r_t1 fade 0 dur:0.3s | r_t2 fade 0 dur:0.3s | r_b1 fade 0 dur:0.3s | r_b2 fade 0 dur:0.3s | q_b1 fade 0 dur:0.3s | q_b2 fade 0 dur:0.3s | q_b3 fade 0 dur:0.3s | q_b4 fade 0 dur:0.3s | q_b5 fade 0 dur:0.3s | q_lbl fade 0 dur:0.3s
    @72%:  cl_top fade 0.9 dur:0.4s | cl_bot fade 0.9 dur:0.4s | cl_lbl label "Measured:\n**2 stripes!**" | cl_lbl pop | sfx pop

// =========================================================================
// SCENE 4 — RULE 3: SUPERPOSITION & MEASUREMENT (A CHORD UNTIL YOU LISTEN)
// =========================================================================
scene "Rule 3: Chords Until Measured" transition:slide
  field bg_s4 stars @(800,450) w:1600 h:900 #cbd5e1 count:26 speed:0.2 layer:bg

  text s4_hd "**RULE 3: SUPERPOSITION & MEASUREMENT**" @(800,52) size:34 #f8fafc
  line s4_ul @(335,80) to:@(1265,80) #4ade80 sw:2.5

  // Left: Two string harmonics blending into a CHORD (superposition!)
  text l4_hd "**A CHORD = WAVES BLENDED**" @(430,142) size:24 #38bdf8
  sim_wave ch_1 @(430,255) w:590 h:105 mode:standing f1:1 f2:1 phase:0 #38bdf8 #38bdf8
  text ch_plus "+" @(430,332) size:36 #facc15
  sim_wave ch_2 @(430,410) w:590 h:105 mode:standing f1:2 f2:2 phase:0 #fb7185 #fb7185
  text ch_eq "=" @(430,490) size:36 #facc15
  sim_wave ch_sum @(430,575) w:590 h:125 mode:superpose f1:1 f2:2 phase:0 #38bdf8 #fb7185
  text ch_cap "Just like a guitar chord carries several notes at once,\na particle sits in a **blend** of allowed states." @(430,695) size:20 #cbd5e1 maxw:590 op:0

  line div4 @(800,125) to:@(800,720) #334155 sw:2 dashed

  // Right: Probability Cloud snapping to ONE spot + Born Rule Bar Chart
  text r4_hd "**MEASURING READS ONE OUTCOME**" @(1195,142) size:24 #facc15
  smooth p_cloud @(1195,280) w:250 h:130 #38bdf8 op:0.65 -44,-6 -26,-34 0,-20 26,-36 46,-6 34,26 4,34 -24,28 -44,18
  circle p_dot @(1195,280) r:16 #4ade80 aura:#4ade80 layer:fg z:12 op:0
  text cld_lbl "Before check: **spread odds**" @(1195,382) size:20 #38bdf8

  chart prob_ch bar "Odds of Each Outcome (%)" [SpotA:50,SpotB:50] @(1195,556) w:520 h:250 #38bdf8
  text interp_note "Physicists still debate *why* it snaps —\nthe odds formula works regardless." @(1195,720) size:18 #94a3b8 maxw:520 op:0

  beat "Wait — how can something be in two places or states at once? Think of a musical chord: one string vibrating in two simple wave shapes blended together."
    @0%:   s4_hd draw dur:0.5s | s4_ul draw dur:0.4s | l4_hd pop | ch_1 pop
    @30%:  ch_plus pop | ch_2 pop
    @60%:  ch_eq pop | ch_sum pop | ch_cap pop | sfx pop

  beat "In quantum maths, that blended wave is called superposition. Rather than a lump of jelly, its height maps the probability of finding the particle at each spot."
    @0%:   div4 draw dur:0.3s | r4_hd pop | p_cloud pop | cld_lbl pop
    @45%:  prob_ch pop ease:spring | sfx pop

  beat "When a detector finally measures it, you never catch half a dot. You get one sharp click — here Spot A — while the odds collapse to that single answer."
    @0%:   p_cloud scale 0.14 dur:0.45s ease:snap | p_cloud fade 0 dur:0.45s | p_dot show | p_dot pop ease:spring | fx burst p_dot #4ade80 | sfx impact weight:mid
    @40%:  cld_lbl label "Measured: **ONE sharp dot (Spot A)!**" | cld_lbl color #4ade80 dur:0.25s | prob_ch set [SpotA:100,SpotB:0] dur:0.5s | interp_note pop

  quiz "Before a detector checks a particle in a 50/50 superposition between Spot A and Spot B, what does standard quantum theory track?" explain:"The wave tracks the shifting probability of landing at A or B (computed from the wave's height squared) — not half an electron sitting in each spot."
    A: Half an electron in A and half in B
    B*: A probability wave giving 50/50 odds on measurement
    C: A solid marble secretly already hidden at A

// =========================================================================
// SCENE 5 — RULE 4: UNCERTAINTY PRINCIPLE (TAP vs HUM)
// =========================================================================
scene "Rule 4: The Tap vs Hum Trade-Off" transition:slide
  var dx = 1.0
  slider dx "Pinch location spread Δx (smaller = tighter spot)" 0.2..3.0 step:0.1

  field bg_s5 stars @(800,450) w:1600 h:900 #cbd5e1 count:26 speed:0.2 layer:bg

  text s5_hd "**RULE 4: UNCERTAINTY — TAP vs HUM**" @(800,52) size:34 #f8fafc
  line s5_ul @(345,80) to:@(1255,80) #fb7185 sw:2.5

  // Top-Left: Short Sharp Snap (Tight location, smeared momentum/pitch)
  text tap_hd "**SHORT SHARP TAP** (tight Δx)" @(415,148) size:23 #fb7185
  path w_tap @(130,260) @(270,260) @(330,260) @(360,235) @(385,295) @(415,180) @(445,320) @(470,225) @(500,260) @(700,260) smooth w:4 #fb7185
  text tap_cap "Exact **spot**!  →  Wildly smeared **pitch / speed**." @(415,358) size:19 #cbd5e1 maxw:580

  // Bottom-Left: Long Smooth Hum (Exact momentum/pitch, smeared location)
  text hum_hd "**LONG SMOOTH HUM** (sharp Δp)" @(415,438) size:23 #38bdf8
  path w_hum @(130,545) @(178,480) @(226,545) @(274,610) @(322,545) @(370,480) @(418,545) @(466,610) @(514,545) @(562,480) @(610,545) @(658,610) @(700,545) smooth w:4 #38bdf8
  text hum_cap "Razor-sharp **pitch / speed**!  →  Spread across **everywhere**." @(415,650) size:19 #cbd5e1 maxw:580

  text s5_myth "Not clumsy gear — a built-in rule of **every wave**." @(415,720) size:19 #facc15 op:0

  line div5 @(795,125) to:@(795,720) #334155 sw:2 dashed

  // Right: Interactive Heisenberg Hyperbola (Δp = 0.5 / Δx)
  plot g_unc "Heisenberg Limit: Δp ≥ 0.5 / Δx (ħ = 1)" @(1195,355) w:620 h:380 #facc15 fn:0.5/x x:0.2..3.0 y:0..3 tangent:dx borderless

  board b_unc @(1195,638) w:620 h:165 align-eq
    Δx · Δp ≥ frac(ħ, 2)
    Δx = {dx:.2f}  →  Δp ≥ {0.5/dx:.2f}

  beat "Heisenberg's uncertainty principle sounds spooky until you listen to a sound wave. Snap a string for a split second — you know exactly where and when it hit, yet its pitch blurs across dozens of tones."
    @0%:   s5_hd draw dur:0.5s | s5_ul draw dur:0.4s | tap_hd pop | w_tap draw dur:1.0s | tap_cap pop | sfx pop

  beat "Now let a pure tone hum smoothly across the whole string. Its pitch is crystal clear, yet you can't point to a single millimetre and say the wave sits right there."
    @0%:   hum_hd pop | w_hum draw dur:1.2s | hum_cap pop | s5_myth pop | sfx swell

  beat "Because quantum particles move as waves, pinching position delta-x tightly pushes momentum spread delta-p sky-high. Drag the slider below to test that trade-off live."
    @0%:   div5 draw dur:0.3s | g_unc draw dur:1.2s | b_unc varcolor dx #fb7185 | b_unc write 1 dur:0.7s | b_unc write 2 dur:0.7s
    @32%:  dx animate 0.25 dur:1.8s ease:smooth
    @68%:  dx animate 2.6 dur:2.0s ease:smooth
    @90%:  dx animate 1.0 dur:0.9s ease:smooth | b_unc boxline 2 #facc15 | sfx chime

// =========================================================================
// SCENE 6 — RULE 5: ENTANGLEMENT (WHERE THE STRING ANALOGY ENDS)
// =========================================================================
scene "Rule 5: Entanglement (Two Orbs, One Rule)" transition:slide
  field bg_s6 stars @(800,450) w:1600 h:900 #cbd5e1 count:28 speed:0.25 layer:bg
  rays r_ent @(800,390) r:240 count:10 #a855f7 spin:9 op:0.15 layer:bg blur:3

  text s6_hd "**RULE 5: ENTANGLEMENT — ONE SHARED RULE**" @(800,52) size:34 #f8fafc
  line s6_ul @(315,80) to:@(1285,80) #a855f7 sw:2.5

  text ent_warn "Where our single-string analogy ends: **two separate particles** share **one linked state**." @(800,126) size:21 #c084fc maxw:1160

  // Shared link line (draws as particles fly apart!)
  line q_link @(345,390) to:@(1255,390) #a855f7 sw:3 dashed op:0 layer:bg z:2

  // Entanglement crystal source in centre
  shape crys use:crystal_src @(800,390) w:96 h:116 shadow layer:mid z:4

  // Two Entangled Particles
  shape orb_a use:ent_orb @(800,390) w:136 h:136 shadow layer:fg z:8 op:0
  shape orb_b use:ent_orb @(800,390) w:136 h:136 shadow layer:fg z:8 op:0

  text lbl_a "**ALICE (Earth)**\nUnmeasured" @(315,525) size:23 #cbd5e1 op:0
  text lbl_b "**BOB (Orbit)**\nUnmeasured" @(1285,525) size:23 #cbd5e1 op:0

  text res_a "UP ↑" @(315,260) size:44 #4ade80 op:0
  text res_b "DOWN ↓" @(1285,260) size:44 #fb7185 op:0

  // Detector eye peeking only at Alice
  shape eye_a use:obs_eye @(175,390) w:98 h:70 shadow layer:fg z:12 op:0

  // No-faster-than-light warning
  text ftl_note "Catch: Alice's reading is **random** — so this sends ==zero faster-than-light messages==.\nThey only spot the perfect opposite match when they **compare notes** normally." @(800,680) size:21 #facc15 maxw:1120 op:0

  beat "Here is where our single-string picture stops short. A crystal can split off two separate particles linked together by one shared quantum rule — called entanglement."
    @0%:   s6_hd draw dur:0.5s | s6_ul draw dur:0.4s | ent_warn pop | crys pop ease:spring | sfx pop
    @42%:  orb_a show | orb_b show | orb_a.sat_ring spin 110 | orb_b.sat_ring spin -110 | orb_a move @(315,390) dur:1.6s ease:smooth | orb_b move @(1285,390) dur:1.6s ease:smooth | q_link fade 0.75 dur:1.4s
    @80%:  lbl_a pop | lbl_b pop

  beat "Send them kilometres apart. Before anyone checks, neither particle has a fixed reading — yet the moment Alice measures UP, Bob's partner turns out DOWN along the exact same axis."
    @0%:   eye_a pop ease:spring | sfx impact weight:mid
    @30%:  orb_a color #4ade80 dur:0.25s | orb_b color #fb7185 dur:0.25s | fx burst orb_a #4ade80 | fx burst orb_b #fb7185 | res_a pop ease:spring | res_b pop ease:spring
    @58%:  lbl_a label "**ALICE (Earth)**\nMeasured: UP" | lbl_b label "**BOB (Orbit)**\nMatches: DOWN"

  beat "Does that beat the speed of light? No — Alice's outcome is completely random, so she cannot steer Bob's result into a secret code. The spooky match only shows up once they compare notes later."
    @0%:   ftl_note pop | sfx chime

// =========================================================================
// SCENE 7 — RECAP & REAL-WORLD PAYOFF
// =========================================================================
scene "Four Rules That Run Modern Tech" transition:fade
  field bg_s7 stars @(800,450) w:1600 h:900 #cbd5e1 count:28 speed:0.25 layer:bg
  rays rays7 @(800,360) r:380 count:12 #38bdf8 spin:5 op:0.08 layer:bg blur:4

  text s7_hd "**QUANTUM MECHANICS IN ONE FRAME**" @(800,56) size:36 #f8fafc
  line s7_ul @(405,84) to:@(1195,84) #4ade80 sw:2.5

  // Clean 2×2 borderless Kurzgesagt layout
  line h_mid @(160,378) to:@(1440,378) #334155 sw:2 dashed
  line v_mid @(800,145) to:@(800,595) #334155 sw:2 dashed

  text q1_t "**1. QUANTISED**" @(460,205) size:28 #38bdf8
  text q1_d "Pinned waves allow only whole-number\nnotes and fixed electron shells." @(460,278) size:21 #cbd5e1 maxw:520

  text q2_t "**2. WAVE & DOT**" @(1140,205) size:28 #facc15
  text q2_d "Spreads like a ripple through space;\nlands as one crisp dot when caught." @(1140,278) size:21 #cbd5e1 maxw:520

  text q3_t "**3. CHORD & TRADE-OFF**" @(460,445) size:28 #4ade80
  text q3_d "States blend until measured; pinching\nspot (Δx) smears speed (Δp)." @(460,518) size:21 #cbd5e1 maxw:520

  text q4_t "**4. ENTANGLED**" @(1140,445) size:28 #c084fc
  text q4_d "Pairs share one linked rule across space,\nwith zero faster-than-light messages." @(1140,518) size:21 #cbd5e1 maxw:520

  text pay_line "Not just weird theory: **lasers**, **microchips**, **MRI scanners**, and **GPS atomic clocks** all depend on these rules." @(800,676) size:22 #f8fafc maxw:1220 op:0

  beat "Put those four rules together and quantum mechanics stops sounding like magic. Nature simply builds its tiniest layers out of discrete, rippling probability waves."
    @0%:   s7_hd draw dur:0.5s | s7_ul draw dur:0.4s | h_mid draw dur:0.4s | v_mid draw dur:0.4s
    @22%:  q1_t pop | q1_d pop | sfx pop
    @45%:  q2_t pop | q2_d pop | sfx pop
    @68%:  q3_t pop | q3_d pop | sfx pop
    @85%:  q4_t pop | q4_d pop | sfx pop

  beat "And despite seeming bizarre, those rules power everyday tech — from lasers and MRI scanners to the silicon chips running the screen in front of you."
    @0%:   pay_line pop | fx burst pay_line #4ade80 | sfx chime
```

```motion
# Match Point — Championship Badminton Final
theme kurzgesagt | backdrop clear-black | grade film | hud off | music tense | light 315 | coords px | ratio 16:9

def player_red
  ellipse floor_sh 0,48 w:38 h:8 #020617 op:0.45 flat
  group leg_back pivot:(-4,16)
    path lb_thigh "M-4,16 L-18,32 L-16,46" sw:9 #1e293b stroke:#0f172a
    path lb_shoe "M-23,46 L-10,46 L-9,42 L-22,42 Z" #ef4444 stroke:#0f172a
  end
  group leg_front pivot:(4,16)
    path lf_thigh "M4,16 L14,32 L22,46" sw:9 #1e293b stroke:#0f172a
    path lf_shoe "M16,46 L30,46 L29,41 L17,42 Z" #f8fafc stroke:#0f172a
  end
  path shorts "M-13,8 L13,8 L16,22 L2,22 L0,15 L-2,22 L-16,22 Z" #0f172a stroke:#020617
  path torso "M-11,-18 L12,-18 L14,9 L-12,9 Z" #dc2626 stroke:#7f1d1d
  rect jersey_stripe -1,-10 w:22 h:4 #f8fafc flat
  group off_arm pivot:(-10,-14)
    path oa "M-10,-14 L-24,-6 L-28,6" sw:6.5 #f1c27d stroke:#7c2d12
  end
  group head pivot:(1,-24)
    circle skull 2,-29 r:10 #f1c27d stroke:#7c2d12
    path hair "M-9,-31 C-9,-41 7,-42 12,-33 C7,-35 -2,-35 -9,-31 Z" #0f172a
    rect headband -8,-33 w:20 h:3.2 #f8fafc flat
    circle eye 7,-29 r:1.4 #0f172a
  end
  group rack_arm pivot:(8,-14)
    path ra "M8,-14 L22,-24 L30,-10" sw:6.5 #f1c27d stroke:#7c2d12
    line shaft 30,-10 to:48,-36 #e2e8f0 sw:2.4
    ellipse frame 53,-44 w:16 h:22 #f8fafc fill:none stroke:#ef4444 sw:2.8 rot:-32
    line str1 48,-49 to:58,-39 #e2e8f0 sw:0.8 op:0.65
    line str2 48,-39 to:58,-49 #e2e8f0 sw:0.8 op:0.65
  end
end

def player_cyan
  ellipse floor_sh 0,48 w:38 h:8 #020617 op:0.45 flat
  group leg_back pivot:(4,16)
    path lb_thigh "M4,16 L18,32 L16,46" sw:9 #0f172a stroke:#020617
    path lb_shoe "M10,46 L23,46 L22,42 L9,42 Z" #38bdf8 stroke:#0c4a6e
  end
  group leg_front pivot:(-4,16)
    path lf_thigh "M-4,16 L-15,32 L-22,46" sw:9 #0f172a stroke:#020617
    path lf_shoe "M-30,46 L-16,46 L-17,42 L-29,41 Z" #f8fafc stroke:#0c4a6e
  end
  path shorts "M-13,8 L13,8 L16,22 L2,22 L0,15 L-2,22 L-16,22 Z" #020617
  path torso "M-12,-18 L11,-18 L12,9 L-14,9 Z" #0284c7 stroke:#0c4a6e
  path collar "M-10,-18 L2,-8 L10,-18 Z" #f8fafc flat
  group off_arm pivot:(10,-14)
    path oa "M10,-14 L24,-6 L29,4" sw:6.5 #e0ac69 stroke:#78350f
  end
  group head pivot:(-1,-24)
    circle skull -2,-29 r:10 #e0ac69 stroke:#78350f
    path hair "M-12,-32 C-7,-42 10,-42 10,-30 C4,-35 -5,-35 -12,-32 Z" #1e293b
    circle eye -7,-29 r:1.4 #0f172a
  end
  group rack_arm pivot:(-8,-14)
    path ra "M-8,-14 L-22,-22 L-30,-8" sw:6.5 #e0ac69 stroke:#78350f
    line shaft -30,-8 to:-48,-36 #cbd5e1 sw:2.4
    ellipse frame -53,-44 w:16 h:22 #f8fafc fill:none stroke:#38bdf8 sw:2.8 rot:32
    line str1 -48,-49 to:-58,-39 #e2e8f0 sw:0.8 op:0.65
    line str2 -48,-39 to:-58,-49 #e2e8f0 sw:0.8 op:0.65
  end
end

def shuttle
  path feathers "M-10,-11 L2,-3 L2,3 L-10,11 L-12,0 Z" #f8fafc stroke:#cbd5e1
  line rib1 -11,-5 to:2,-2 #94a3b8 sw:1
  line rib2 -11,5 to:2,2 #94a3b8 sw:1
  circle cork 4,0 r:5 #facc15 stroke:#78350f
  rect band 0,-3.5 w:2.2 h:7 #ef4444 flat
end

def net_post
  rect base -8,76 w:16 h:10 #1e293b stroke:#0f172a
  rect pole -4,-74 w:8 h:152 #475569 stroke:#0f172a
  rect tape -6,-74 w:12 h:12 #f8fafc flat
  path mesh_body "M-2,-62 L2,-62 L2,32 L-2,32 Z" #cbd5e1 op:0.35 flat
end

scene "Deciding Point: 20 - 20" transition:fade
  rect arena_wall 800,320 w:1680 h:660 #050b16 flat layer:bg
  rect upper_tier 800,195 w:1680 h:220 #0b1629 flat layer:bg
  rect lower_tier 800,385 w:1680 h:190 #0f1d33 flat layer:bg
  rect ad_board 800,502 w:1680 h:38 #1e293b stroke:#334155 flat layer:bg
  text ad_l "WORLD TOUR FINALS" @(330,502) size:16 #94a3b8 layer:bg
  text ad_r "MATCH POINT" @(1280,502) size:16 #ef4444 layer:bg

  swarm crowd_top @(800,220) w:1560 h:160 count:55 #334155 layout:grid shape:dot layer:bg op:0.45
  swarm crowd_low @(800,380) w:1540 h:140 count:48 #1e293b layout:grid shape:dot layer:bg op:0.65
  swarm flashes @(800,300) w:1480 h:220 count:14 #e0f2fe layout:cluster shape:diamond layer:bg op:0.25

  beam light_l from:@(260,0) to:@(460,645) spread:270 #e0f2fe op:0.16 layer:bg
  beam light_c from:@(800,0) to:@(800,660) spread:380 #bae6fd op:0.12 layer:bg
  beam light_r from:@(1340,0) to:@(1140,645) spread:270 #e0f2fe op:0.16 layer:bg

  poly apron 0,520 1600,520 1600,900 0,900 #0c1f2e flat layer:bg
  poly mat_surface 240,565 1360,565 1510,730 90,730 #0f766e stroke:#f8fafc sw:3 flat layer:bg
  poly court_in 285,578 1315,578 1445,714 155,714 #0d9488 stroke:#f8fafc sw:2 flat layer:bg

  line far_side 240,565 to:1360,565 #f8fafc sw:3 layer:bg
  line near_side 90,730 to:1510,730 #f8fafc sw:3.5 layer:bg
  line back_l 240,565 to:90,730 #f8fafc sw:3 layer:bg
  line back_r 1360,565 to:1510,730 #f8fafc sw:3 layer:bg
  line srv_l 630,565 to:590,730 #f8fafc sw:2.5 layer:bg
  line srv_r 970,565 to:1010,730 #f8fafc sw:2.5 layer:bg
  line mid_l 205,647 to:610,647 #f8fafc sw:2 layer:bg
  line mid_r 990,647 to:1395,647 #f8fafc sw:2 layer:bg
  line ctr_l 800,565 to:800,730 #e2e8f0 sw:2 dashed layer:bg

  rect score_bg 800,72 w:540 h:66 #020617 op:0.88 stroke:#334155 sw:2 flat layer:fg
  rect score_r_bar 635,72 w:195 h:48 #991b1b flat layer:fg
  rect score_c_bar 965,72 w:195 h:48 #075985 flat layer:fg
  text lbl_r "LIN (CHN)  20" @(635,72) size:22 #f8fafc layer:fg
  text lbl_c "GINTING (INA)  20" @(965,72) size:22 #f8fafc layer:fg
  text lbl_g "G3" @(800,72) size:20 #facc15 layer:fg

  shape p_red use:player_red @(545,602) w:135 h:195 shadow layer:mid
  shape p_cyan use:player_cyan @(1295,610) w:135 h:195 shadow layer:mid
  shape bird use:shuttle @(612,592) w:30 h:24 layer:fg
  shape net_far use:net_post @(800,518) w:30 h:165 layer:mid op:0.65
  line net_cord 800,450 to:800,660 #f8fafc sw:4 layer:mid
  line net_mesh1 798,480 to:802,660 #cbd5e1 sw:2 op:0.5 layer:mid
  rect net_post_fg 800,656 w:14 h:155 #334155 stroke:#0f172a layer:fg
  rect net_tape_fg 800,582 w:16 h:14 #f8fafc flat layer:fg

  path p_serve @(612,592) @(790,468) @(988,542) @(1045,582) smooth style:dotted w:2 #38bdf8 op:0 hidden

  kinetic k_open "DEUCE · 20–20" @(800,260) size:72 #facc15 layer:fg

  beat "Game three. Twenty all. One rally decides the championship."
    @0%:   k_open pop ease:spring | p_red.rack_arm rotate -18 | p_cyan cycle bob period:1.1s amp:4
    @30%:  k_open fade 0 dur:0.7s | cam @(820,565) zoom:1.18 dur:1.4s ease:smooth
    @65%:  p_red.rack_arm rotate 34 | sfx pop pitch:+3 | bird follow p_serve dur:0.95s ease:out orient trail
    @90%:  p_cyan move @(1095,618) dur:0.65s ease:out

scene "High-Tempo Exchange" transition:none
  rect arena_wall 800,320 w:1680 h:660 #050b16 flat layer:bg
  rect upper_tier 800,195 w:1680 h:220 #0b1629 flat layer:bg
  rect lower_tier 800,385 w:1680 h:190 #0f1d33 flat layer:bg
  rect ad_board 800,502 w:1680 h:38 #1e293b stroke:#334155 flat layer:bg
  text ad_l "WORLD TOUR FINALS" @(330,502) size:16 #94a3b8 layer:bg
  text ad_r "MATCH POINT" @(1280,502) size:16 #ef4444 layer:bg

  swarm crowd_top @(800,220) w:1560 h:160 count:55 #334155 layout:grid shape:dot layer:bg op:0.45
  swarm crowd_low @(800,380) w:1540 h:140 count:48 #1e293b layout:grid shape:dot layer:bg op:0.65

  beam light_l from:@(260,0) to:@(460,645) spread:270 #e0f2fe op:0.18 layer:bg
  beam light_c from:@(800,0) to:@(800,660) spread:380 #bae6fd op:0.12 layer:bg
  beam light_r from:@(1340,0) to:@(1140,645) spread:270 #e0f2fe op:0.18 layer:bg

  poly apron 0,520 1600,520 1600,900 0,900 #0c1f2e flat layer:bg
  poly mat_surface 240,565 1360,565 1510,730 90,730 #0f766e stroke:#f8fafc sw:3 flat layer:bg
  poly court_in 285,578 1315,578 1445,714 155,714 #0d9488 stroke:#f8fafc sw:2 flat layer:bg

  line far_side 240,565 to:1360,565 #f8fafc sw:3 layer:bg
  line near_side 90,730 to:1510,730 #f8fafc sw:3.5 layer:bg
  line back_l 240,565 to:90,730 #f8fafc sw:3 layer:bg
  line back_r 1360,565 to:1510,730 #f8fafc sw:3 layer:bg
  line srv_l 630,565 to:590,730 #f8fafc sw:2.5 layer:bg
  line srv_r 970,565 to:1010,730 #f8fafc sw:2.5 layer:bg
  line mid_l 205,647 to:610,647 #f8fafc sw:2 layer:bg
  line mid_r 990,647 to:1395,647 #f8fafc sw:2 layer:bg
  line ctr_l 800,565 to:800,730 #e2e8f0 sw:2 dashed layer:bg

  rect score_bg 800,72 w:540 h:66 #020617 op:0.88 stroke:#334155 sw:2 flat layer:fg
  rect score_r_bar 635,72 w:195 h:48 #991b1b flat layer:fg
  rect score_c_bar 965,72 w:195 h:48 #075985 flat layer:fg
  text lbl_r "LIN (CHN)  20" @(635,72) size:22 #f8fafc layer:fg
  text lbl_c "GINTING (INA)  20" @(965,72) size:22 #f8fafc layer:fg
  text lbl_g "G3" @(800,72) size:20 #facc15 layer:fg

  shape p_red use:player_red @(545,602) w:135 h:195 shadow layer:mid
  shape p_cyan use:player_cyan @(1095,618) w:135 h:195 shadow layer:mid
  shape bird use:shuttle @(1045,582) w:30 h:24 layer:fg
  shape net_far use:net_post @(800,518) w:30 h:165 layer:mid op:0.65
  line net_cord 800,450 to:800,660 #f8fafc sw:4 layer:mid
  rect net_post_fg 800,656 w:14 h:155 #334155 stroke:#0f172a layer:fg
  rect net_tape_fg 800,582 w:16 h:14 #f8fafc flat layer:fg

  path p_lift @(1045,582) @(810,210) @(420,165) @(275,350) smooth style:glow w:2 #38bdf8 op:0 hidden
  path p_drop @(275,350) @(610,335) @(812,442) @(895,532) smooth style:glow w:2 #ef4444 op:0 hidden
  path p_net @(895,532) @(805,436) @(715,498) @(675,546) smooth style:glow w:2 #38bdf8 op:0 hidden
  path p_flick @(675,546) @(835,280) @(1225,175) @(1375,320) smooth style:glow w:2 #ef4444 op:0 hidden

  text spd_tag "RALLY SPEED: 0 km/h" @(1345,145) size:20 #facc15 layer:fg op:0

  beat "Deep lift sends Red scrambling to the backhand corner."
    @0%:   p_cyan.rack_arm rotate -48 | sfx mix(paper + pop) pitch:+5 | bird follow p_lift dur:1.05s ease:out orient trail
    @15%:  cam @(660,470) zoom:1.12 dur:1.1s ease:smooth | spd_tag fade 1 dur:0.4s
    @30%:  p_red move @(295,595) dur:0.95s ease:smooth | spd_tag label "RALLY SPEED: 185 km/h"

  beat "Tight sliced drop drags Cyan forward to the tape."
    @0%:   p_red move @(295,435) dur:0.35s ease:out | p_red.rack_arm rotate 45
    @15%:  p_red move @(305,595) dur:0.45s ease:in | sfx tick pitch:+6 | bird follow p_drop dur:0.85s ease:linear orient trail
    @25%:  spd_tag label "RALLY SPEED: 162 km/h"
    @45%:  p_cyan move @(925,620) dur:0.75s ease:out | cam @(820,520) zoom:1.28 dur:0.9s ease:smooth

  beat "Hairpin net reply forces a desperate lift!"
    @0%:   p_cyan.rack_arm rotate 28 | sfx glass pitch:+8 | bird follow p_net dur:0.6s ease:linear orient trail
    @30%:  p_red move @(645,612) dur:0.55s ease:out
    @55%:  p_red.rack_arm rotate -52 | sfx pop pitch:+6 | bird follow p_flick dur:0.95s ease:out orient trail
    @65%:  cam @(1160,420) zoom:1.22 dur:0.9s ease:smooth | spd_tag label "RALLY SPEED: 210 km/h"
    @75%:  p_cyan move @(1345,602) dur:0.8s ease:smooth

scene "The 412 km/h Jump Smash" transition:none
  rect arena_wall 800,320 w:1680 h:660 #050b16 flat layer:bg
  rect upper_tier 800,195 w:1680 h:220 #0b1629 flat layer:bg
  rect lower_tier 800,385 w:1680 h:190 #0f1d33 flat layer:bg
  rect ad_board 800,502 w:1680 h:38 #1e293b stroke:#334155 flat layer:bg

  swarm crowd_top @(800,220) w:1560 h:160 count:55 #334155 layout:grid shape:dot layer:bg op:0.45
  swarm crowd_low @(800,380) w:1540 h:140 count:48 #1e293b layout:grid shape:dot layer:bg op:0.65

  beam light_l from:@(260,0) to:@(460,645) spread:270 #e0f2fe op:0.18 layer:bg
  beam light_r from:@(1340,0) to:@(1140,645) spread:320 #38bdf8 op:0.24 layer:bg

  poly apron 0,520 1600,520 1600,900 0,900 #0c1f2e flat layer:bg
  poly mat_surface 240,565 1360,565 1510,730 90,730 #0f766e stroke:#f8fafc sw:3 flat layer:bg
  poly court_in 285,578 1315,578 1445,714 155,714 #0d9488 stroke:#f8fafc sw:2 flat layer:bg

  line far_side 240,565 to:1360,565 #f8fafc sw:3 layer:bg
  line near_side 90,730 to:1510,730 #f8fafc sw:3.5 layer:bg
  line back_l 240,565 to:90,730 #f8fafc sw:3 layer:bg
  line back_r 1360,565 to:1510,730 #f8fafc sw:3 layer:bg
  line srv_l 630,565 to:590,730 #f8fafc sw:2.5 layer:bg
  line srv_r 970,565 to:1010,730 #f8fafc sw:2.5 layer:bg
  line mid_l 205,647 to:610,647 #f8fafc sw:2 layer:bg
  line mid_r 990,647 to:1395,647 #f8fafc sw:2 layer:bg
  line ctr_l 800,565 to:800,730 #e2e8f0 sw:2 dashed layer:bg

  rect score_bg 800,72 w:540 h:66 #020617 op:0.88 stroke:#334155 sw:2 flat layer:fg
  rect score_r_bar 635,72 w:195 h:48 #991b1b flat layer:fg
  rect score_c_bar 965,72 w:195 h:48 #075985 flat layer:fg
  text lbl_r "LIN (CHN)  20" @(635,72) size:22 #f8fafc layer:fg
  text lbl_c "GINTING (INA)  20" @(965,72) size:22 #f8fafc layer:fg
  text lbl_g "G3" @(800,72) size:20 #facc15 layer:fg

  shape p_red use:player_red @(645,612) w:135 h:195 shadow layer:mid
  shape p_cyan use:player_cyan @(1345,602) w:135 h:195 shadow layer:mid
  shape bird use:shuttle @(1375,320) w:30 h:24 layer:fg
  shape net_far use:net_post @(800,518) w:30 h:165 layer:mid op:0.65
  line net_cord 800,450 to:800,660 #f8fafc sw:4 layer:mid
  rect net_post_fg 800,656 w:14 h:155 #334155 stroke:#0f172a layer:fg
  rect net_tape_fg 800,582 w:16 h:14 #f8fafc flat layer:fg

  speedlines rush @(800,450) dir:left count:28 #38bdf8 speed:2.4 op:0 layer:fg

  path p_smash @(1330,275) @(805,465) @(490,625) sharp style:glow w:5 #38bdf8 op:0 hidden
  path p_deflect @(490,625) @(790,340) @(1180,290) smooth style:glow w:3 #ef4444 op:0 hidden

  kinetic k_spd "412 km/h SMASH!" @(800,260) size:84 #38bdf8 layer:fg op:0

  beat "Cyan launches a full-extension jump smash down the line!"
    @0%:   p_cyan move @(1365,365) dur:0.42s ease:out | p_cyan.rack_arm rotate -65 | cam @(1280,360) zoom:1.55 dur:0.45s ease:out
    @32%:  p_cyan.rack_arm rotate 72 | sfx mix(glass + sub) pitch:+2 @(1330,275) | fx burst @(1330,275) #38bdf8 | rush fade 0.55 dur:0.15s
    @38%:  cam @(720,480) zoom:1.08 dur:0.35s ease:snap | cam shake amp:22 dur:0.4s | bird follow p_smash dur:0.32s ease:linear orient trail
    @42%:  k_spd pop ease:spring | p_red move @(465,620) dur:0.28s ease:out
    @66%:  p_cyan move @(1315,610) dur:0.45s ease:in | rush fade 0 dur:0.25s

  beat "Impossible reflex block! Red turns pure defense into a lethal dive."
    @0%:   k_spd fade 0 dur:0.3s | sfx mix(metal + sub) pitch:+4 @(490,625) | fx burst @(490,625) #ef4444
    @12%:  p_red.rack_arm rotate -22 | bird follow p_deflect dur:0.75s ease:out orient trail
    @25%:  cam @(900,450) zoom:1.18 dur:0.7s ease:smooth | p_cyan move @(1140,602) dur:0.65s ease:out

scene "The Diving Winner" transition:none
  rect arena_wall 800,320 w:1680 h:660 #050b16 flat layer:bg
  rect upper_tier 800,195 w:1680 h:220 #0b1629 flat layer:bg
  rect lower_tier 800,385 w:1680 h:190 #0f1d33 flat layer:bg
  rect ad_board 800,502 w:1680 h:38 #1e293b stroke:#334155 flat layer:bg

  swarm crowd_top @(800,220) w:1560 h:160 count:65 #facc15 layout:grid shape:dot layer:bg op:0.35
  swarm crowd_low @(800,380) w:1540 h:140 count:48 #334155 layout:grid shape:dot layer:bg op:0.65

  beam light_l from:@(260,0) to:@(460,645) spread:320 #ef4444 op:0.22 layer:bg
  beam light_c from:@(800,0) to:@(800,660) spread:380 #bae6fd op:0.12 layer:bg
  beam light_r from:@(1340,0) to:@(1140,645) spread:270 #e0f2fe op:0.15 layer:bg

  poly apron 0,520 1600,520 1600,900 0,900 #0c1f2e flat layer:bg
  poly mat_surface 240,565 1360,565 1510,730 90,730 #0f766e stroke:#f8fafc sw:3 flat layer:bg
  poly court_in 285,578 1315,578 1445,714 155,714 #0d9488 stroke:#f8fafc sw:2 flat layer:bg

  line far_side 240,565 to:1360,565 #f8fafc sw:3 layer:bg
  line near_side 90,730 to:1510,730 #f8fafc sw:3.5 layer:bg
  line back_l 240,565 to:90,730 #f8fafc sw:3 layer:bg
  line back_r 1360,565 to:1510,730 #f8fafc sw:3 layer:bg
  line srv_l 630,565 to:590,730 #f8fafc sw:2.5 layer:bg
  line srv_r 970,565 to:1010,730 #f8fafc sw:2.5 layer:bg
  line mid_l 205,647 to:610,647 #f8fafc sw:2 layer:bg
  line mid_r 990,647 to:1395,647 #f8fafc sw:2 layer:bg
  line ctr_l 800,565 to:800,730 #e2e8f0 sw:2 dashed layer:bg

  rect score_bg 800,72 w:540 h:66 #020617 op:0.88 stroke:#334155 sw:2 flat layer:fg
  rect score_r_bar 635,72 w:195 h:48 #dc2626 flat layer:fg
  rect score_c_bar 965,72 w:195 h:48 #075985 flat layer:fg
  text lbl_r "LIN (CHN)  20" @(635,72) size:22 #f8fafc layer:fg
  text lbl_c "GINTING (INA)  20" @(965,72) size:22 #f8fafc layer:fg
  text lbl_g "G3" @(800,72) size:20 #facc15 layer:fg

  shape p_red use:player_red @(465,620) w:135 h:195 shadow layer:mid
  shape p_cyan use:player_cyan @(1140,602) w:135 h:195 shadow layer:mid
  shape bird use:shuttle @(1180,290) w:30 h:24 layer:fg
  shape net_far use:net_post @(800,518) w:30 h:165 layer:mid op:0.65
  line net_cord 800,450 to:800,660 #f8fafc sw:4 layer:mid
  rect net_post_fg 800,656 w:14 h:155 #334155 stroke:#0f172a layer:fg
  rect net_tape_fg 800,582 w:16 h:14 #f8fafc flat layer:fg

  path p_winner @(1180,290) @(805,468) @(360,640) @(220,692) smooth style:glow w:5 #facc15 op:0 hidden
  ring mark_in @(220,692) w:64 h:22 #22c55e sw:4 op:0 layer:mid

  kinetic k_in "IN! GAME, SET, MATCH!" @(800,260) size:78 #facc15 layer:fg op:0

  beat "Cross-court cut! Red dives across the full length of the court..."
    @0%:   p_cyan.rack_arm rotate 40 | sfx mix(glass + sub) pitch:-2 @(1180,290) | bird follow p_winner dur:0.78s ease:out orient trail
    @22%:  p_red move @(325,642) dur:0.55s ease:out | p_red rotate -58 dur:0.4s ease:out
    @42%:  cam @(280,665) zoom:2.1 dur:0.55s ease:out
    @68%:  fx ripple @(220,692) #22c55e | mark_in fade 1 dur:0.15s | sfx impact weight:heavy @(220,692)

  beat "Millimetres inside the sideline! Lin collapses as the arena erupts."
    @0%:   k_in pop ease:spring | lbl_r label "LIN (CHN)  20" | lbl_c label "GINTING (INA)  21" | fx confetti @(800,200) #facc15
    @20%:  cam reset dur:1.2s ease:smooth | p_cyan.rack_arm rotate -60 | p_cyan cycle bounce period:0.8s amp:14
    @45%:  sfx chime pitch:+7 | p_red rotate -76 dur:0.6s ease:out

```

```motion
# Championship Point — Game 3
theme modern-dark | backdrop clear-black | stroke clean | grade film | light 315 | coords px | ratio 16:9 | hud off | music tense | ambient drone

scene "Championship Point"

  // ── Bespoke Articulated Assets ────────────────────────────
  def fan_sil
    circle fhead 0,-8 r:7 #1e293b flat
    path fbody "-11,10 C-11,-1 11,-1 11,10 Z" #172033 flat
  end

  def umpire_chair
    path leg_l "-16,46 L-6,-6 L-2,-6 L-12,46 Z" #cbd5e1 flat
    path leg_r "16,46 L6,-6 L2,-6 L12,46 Z" #cbd5e1 flat
    rect rung1 0,32 w:26 h:3 #94a3b8 flat
    rect rung2 0,18 w:21 h:3 #94a3b8 flat
    rect rung3 0,4 w:16 h:3 #94a3b8 flat
    rect seat 0,-6 w:28 h:6 #334155 flat
    rect backrest -10,-20 w:5 h:22 #475569 flat
    circle uhead 2,-31 r:6 #d9a077 flat
    path uhair "-4,-33 C-3,-39 7,-39 8,-33 Z" #0f172a flat
    path utorso "-8,-24 L8,-24 L10,-8 L-8,-8 Z" #f8fafc flat
    rect tablet 12,-14 w:8 h:5 #0f172a flat
  end

  def player_red
    group leg_l pivot:(-4,10)
      tube thigh_l "M-4,10 L-13,25" sw:7 #c9926b
      tube shin_l "M-13,25 L-17,38" sw:5.5 #c9926b
      rect sock_l -16,35 w:6 h:6 #f8fafc flat
      path shoe_l "M-21,39 L-8,39 L-6,43 L-21,43 Z" #f8fafc flat
      rect sole_l -14,42 w:15 h:2 #ef4444 flat
    end
    group leg_r pivot:(5,10)
      tube thigh_r "M5,10 L14,25" sw:7.5 #e0aa82
      tube shin_r "M14,25 L16,38" sw:6 #e0aa82
      rect sock_r 16,35 w:6 h:6 #f8fafc flat
      path shoe_r "M11,39 L26,39 L29,43 L11,43 Z" #f8fafc flat
      rect sole_r 20,42 w:18 h:2 #ef4444 flat
    end
    group arm_l pivot:(-6,-12)
      tube l_upper "M-6,-12 L-19,-3" sw:5.5 #c9926b
      tube l_fore "M-19,-3 L-27,-12" sw:4.5 #c9926b
      circle l_hand -28,-13 r:2.8 #c9926b flat
    end
    group torso pivot:(0,10)
      path shorts "M-10,2 L11,2 L14,13 L2,13 L0,9 L-2,13 L-13,13 Z" #0f172a
      path shirt "M-9,-15 L9,-15 L11,4 L-10,4 Z" #dc2626
      path stripe "M-9,-6 L10,-12 L10,-7 L-9,-1 Z" #f8fafc op:0.88 flat
      rect neck -2,-19 w:6 h:6 #e0aa82 flat
      circle head 2,-26 r:8.5 #e0aa82
      path hair "M-6,-28 C-5,-37 8,-37 11,-29 C6,-31 -2,-30 -6,-26 Z" #1e293b
      path hband "M-6,-28 L10,-28 L10,-26 L-6,-26 Z" #f8fafc flat
      circle eye 6,-25 r:1.2 #0f172a flat
    end
    group arm_r pivot:(6,-13)
      tube sleeve_r "M6,-13 L15,-10" sw:6.5 #dc2626
      tube r_upper "M13,-10 L21,-4" sw:5 #e0aa82
      tube r_fore "M21,-4 L28,-12" sw:4.2 #e0aa82
      rect wrist 26,-11 w:4 h:3 #f8fafc flat
      circle r_hand 29,-13 r:2.8 #e0aa82 flat
      tube shaft "M29,-13 L38,-28" sw:1.8 #cbd5e1
      ellipse rhead 41,-34 w:11 h:14 #f8fafc op:0.22 flat
      path str1 "M37,-35 L45,-33" #f8fafc op:0.7
      path str2 "M38,-31 L44,-29" #f8fafc op:0.7
      path str3 "M40,-40 L42,-28" #f8fafc op:0.7
      path rrim "M36,-38 C39,-44 46,-41 46,-33 C46,-25 38,-25 36,-31 L36,-37.5" #facc15
    end
  end

  def player_cyan
    group leg_l pivot:(4,10)
      tube thigh_l "M4,10 L13,25" sw:7 #c9926b
      tube shin_l "M13,25 L17,38" sw:5.5 #c9926b
      rect sock_l 16,35 w:6 h:6 #f8fafc flat
      path shoe_l "M21,39 L8,39 L6,43 L21,43 Z" #f8fafc flat
      rect sole_l 14,42 w:15 h:2 #0ea5e9 flat
    end
    group leg_r pivot:(-5,10)
      tube thigh_r "M-5,10 L-14,25" sw:7.5 #e0aa82
      tube shin_r "M-14,25 L-16,38" sw:6 #e0aa82
      rect sock_r -16,35 w:6 h:6 #f8fafc flat
      path shoe_r "M-11,39 L-26,39 L-29,43 L-11,43 Z" #f8fafc flat
      rect sole_r -20,42 w:18 h:2 #0ea5e9 flat
    end
    group arm_l pivot:(6,-12)
      tube l_upper "M6,-12 L19,-3" sw:5.5 #c9926b
      tube l_fore "M19,-3 L27,-12" sw:4.5 #c9926b
      circle l_hand 28,-13 r:2.8 #c9926b flat
    end
    group torso pivot:(0,10)
      path shorts "M10,2 L-11,2 L-14,13 L-2,13 L0,9 L2,13 L13,13 Z" #1e293b
      path shirt "M9,-15 L-9,-15 L-11,4 L10,4 Z" #f8fafc
      path stripe "M9,-6 L-10,-12 L-10,-7 L9,-1 Z" #0284c7 op:0.92 flat
      rect neck 2,-19 w:6 h:6 #e0aa82 flat
      circle head -2,-26 r:8.5 #e0aa82
      path hair "M6,-28 C5,-37 -8,-37 -11,-29 C-6,-31 2,-30 6,-26 Z" #0f172a
      path hband "M6,-28 L-10,-28 L-10,-26 L6,-26 Z" #0ea5e9 flat
      circle eye -6,-25 r:1.2 #0f172a flat
    end
    group arm_r pivot:(-6,-13)
      tube sleeve_r "M-6,-13 L-15,-10" sw:6.5 #0284c7
      tube r_upper "M-13,-10 L-21,-4" sw:5 #e0aa82
      tube r_fore "M-21,-4 L-28,-12" sw:4.2 #e0aa82
      rect wrist -26,-11 w:4 h:3 #0ea5e9 flat
      circle r_hand -29,-13 r:2.8 #e0aa82 flat
      tube shaft "M-29,-13 L-38,-28" sw:1.8 #cbd5e1
      ellipse rhead -41,-34 w:11 h:14 #e0f2fe op:0.24 flat
      path str1 "M-37,-35 L-45,-33" #f8fafc op:0.7
      path str2 "M-38,-31 L-44,-29" #f8fafc op:0.7
      path str3 "M-40,-40 L-42,-28" #f8fafc op:0.7
      path rrim "M-36,-38 C-39,-44 -46,-41 -46,-33 C-46,-25 -38,-25 -36,-31 L-36,-37.5" #38bdf8
    end
  end

  def shuttle_pro
    path skirt "M-32,-18 L-6,-6 L-6,6 L-32,18 Z" #f8fafc op:0.94
    path rib1 "M-31,-14 L-6,-4" #cbd5e1
    path rib2 "M-32,-5 L-6,-1" #cbd5e1
    path rib3 "M-32,5 L-6,1" #cbd5e1
    path rib4 "M-31,14 L-6,4" #cbd5e1
    rect band -8,0 w:4 h:12 #ef4444 flat
    path cork "M-6,-6 C4,-7 10,-3 10,0 C10,3 4,7 -6,6 Z" #f8fafc
  end

  // ── Plane 1: Dark Stadium Bowl, LED Boards & Overhead Trusses ──
  rect ceiling @(800,115) w:1640 h:240 #050811 flat layer:bg z:1
  rect tier_top @(800,260) w:1640 h:120 #09101f flat layer:bg z:2
  rect tier_mid @(800,360) w:1640 h:110 #0d1629 flat layer:bg z:3
  rect tier_low @(800,435) w:1640 h:60 #111c33 flat layer:bg z:4

  swarm crowd_hi @(800,275) w:1520 h:90 count:52 use:fan_sil size:26 layout:grid layer:bg z:5 op:0.75
  swarm crowd_lo @(800,380) w:1540 h:110 count:58 use:fan_sil size:30 layout:grid layer:bg z:6 op:0.85
  field flashes sparks @(800,315) w:1460 h:200 #f8fafc count:16 speed:0.45 layer:bg z:7

  // Arena roof lighting truss & halogen fixtures
  rect truss_bar @(800,118) w:1440 h:10 #1e293b flat layer:bg z:8
  rect lamp1 @(310,126) w:90 h:10 #f8fafc flat aura:#e0f2fe z:9
  rect lamp2 @(800,126) w:120 h:10 #f8fafc flat aura:#e0f2fe z:9
  rect lamp3 @(1290,126) w:90 h:10 #f8fafc flat aura:#e0f2fe z:9

  // LED perimeter sponsor boards behind far court edge
  poly led_wall 220,452 1380,452 1410,506 190,506 #0f172a flat z:10 stroke:#1e3a5f
  rect led_strip_top @(800,456) w:1165 h:4 #0ea5e9 flat z:11 op:0.8
  rect led_strip_l @(350,480) w:210 h:32 #7f1d1d flat z:11 op:0.85
  rect led_strip_c @(800,480) w:320 h:32 #0c4a6e flat z:11 op:0.9
  rect led_strip_r @(1250,480) w:210 h:32 #7f1d1d flat z:11 op:0.85
  text led_t1 "TOKYO ARENA" @(350,480) size:16 #fca5a5 z:12
  text led_t2 "WORLD FINALS · COURT 1" @(800,480) size:17 #e0f2fe z:12
  text led_t3 "DECIDER · GAME 3" @(1250,480) size:16 #fca5a5 z:12

  // Volumetric stadium spotlight cones
  beam spot_l from:@(310,130) to:@(470,660) spread:320 #e0f2fe op:0.11 z:14
  beam spot_c from:@(800,130) to:@(800,645) spread:380 #f8fafc op:0.12 z:14
  beam spot_r from:@(1290,130) to:@(1140,660) spread:320 #e0f2fe op:0.11 z:14

  // ── Plane 2: Oblique 2.5D Badminton Court (Far Skew +855 / Near Skew +745) ──
  poly floor_bg -30,505 1630,505 1630,900 -30,900 #07111e flat z:20
  poly mat_surround 265,505 1450,505 1570,830 -30,830 #0c2340 flat z:22 stroke:#1e3a5f
  poly court_mat 335,530 1375,530 1450,770 40,770 #047857 flat z:25
  poly court_shine 335,530 1375,530 1120,660 220,660 #10b981 op:0.12 flat z:26

  // Crisp BWF perspective-foreshortened white court lines
  line bl_far @(335,530) to:@(1375,530) #f8fafc sw:3.5 z:28
  line bl_near @(40,770) to:@(1450,770) #f8fafc sw:4.5 z:28
  line sl_left @(335,530) to:@(40,770) #f8fafc sw:4 z:28
  line sl_right @(1375,530) to:@(1450,770) #f8fafc sw:4 z:28
  line sng_far @(313,548) to:@(1381,548) #f8fafc sw:2.5 z:28
  line sng_near @(62,752) to:@(1444,752) #f8fafc sw:3.2 z:28
  line ctr_l @(188,650) to:@(619,650) #f8fafc sw:2.8 z:28
  line ctr_r @(981,650) to:@(1412,650) #f8fafc sw:2.8 z:28
  line ssl_l @(701,530) to:@(536,770) #f8fafc sw:3 z:28
  line ssl_r @(1009,530) to:@(954,770) #f8fafc sw:3 z:28
  line dlsl_l @(394,530) to:@(120,770) #f8fafc sw:2.8 z:28
  line dlsl_r @(1316,530) to:@(1370,770) #f8fafc sw:2.8 z:28
  line net_floor @(855,530) to:@(745,770) #cbd5e1 sw:2 op:0.45 z:29

  // Far-side official umpire chair & line judge silhouettes
  shape ump use:umpire_chair @(892,462) w:96 h:148 z:40 shadow
  circle lj_l @(282,520) r:10 #334155 z:38
  circle lj_r @(1426,520) r:10 #334155 z:38

  // ── Ground Contact Shadows (Read 3D Elevation Instantly!) ──
  ellipse sh_p1 @(470,655) w:110 h:26 #020617 op:0.55 flat z:46
  ellipse sh_p2 @(1065,650) w:110 h:26 #020617 op:0.55 flat z:46
  ellipse sh_bird @(965,648) w:20 h:7 #020617 op:0.45 flat z:47

  // ── Angled 2.5D Badminton Net (Far Post 855,435..530 → Near Post 745,640..770) ──
  line post_far @(855,435) to:@(855,530) #94a3b8 sw:5 z:49
  poly net_mesh 855,438 745,642 745,705 855,483 #0f172a op:0.44 flat z:58
  line net_v1 @(840,464) to:@(840,514) #e2e8f0 sw:1 op:0.35 z:59
  line net_v2 @(824,492) to:@(824,545) #e2e8f0 sw:1 op:0.35 z:59
  line net_v3 @(809,521) to:@(809,576) #e2e8f0 sw:1 op:0.35 z:59
  line net_v4 @(793,550) to:@(793,607) #e2e8f0 sw:1 op:0.35 z:59
  line net_v5 @(778,579) to:@(778,638) #e2e8f0 sw:1 op:0.35 z:59
  line net_v6 @(763,607) to:@(763,670) #e2e8f0 sw:1 op:0.35 z:59
  line net_h1 @(855,447) to:@(745,656) #e2e8f0 sw:1 op:0.35 z:59
  line net_h2 @(855,459) to:@(745,673) #e2e8f0 sw:1 op:0.35 z:59
  line net_h3 @(855,471) to:@(745,689) #e2e8f0 sw:1 op:0.35 z:59
  line net_bot @(855,483) to:@(745,705) #cbd5e1 sw:2 op:0.75 z:60
  poly net_tape 855,432 745,636 745,646 855,441 #f8fafc flat z:61
  line post_near @(745,640) to:@(745,770) #cbd5e1 sw:7 z:62

  // ── Hero Athletes & Feathered Shuttlecock ─────────────────
  shape p2 use:player_cyan @(1065,562) w:206 h:206 z:55 shadow
  shape p1 use:player_red @(470,567) w:212 h:212 z:65 shadow
  shape shuttle use:shuttle_pro @(965,565) w:34 h:34 z:72

  // High-impact smash speedlines (flashed dynamically on thunderous hits)
  speedlines sl_r @(800,470) dir:right count:26 #fde047 speed:2.8 op:0 z:78
  speedlines sl_l @(800,470) dir:left count:26 #7dd3fc speed:2.8 op:0 z:78

  // ── Broadcast Scorebug & Diegetic Callouts (Zero Voiceover) ──
  rect sb_bg @(800,52) w:560 h:54 #090e1a op:0.90 flat z:90 stroke:#334155
  rect sb_red_bar @(530,52) w:8 h:54 #ef4444 flat z:91
  rect sb_cyn_bar @(1070,52) w:8 h:54 #0ea5e9 flat z:91
  text sb_p1 "V. ROSSI" @(622,52) size:22 #f8fafc z:92
  text sb_s1 "21" @(742,52) size:30 #facc15 z:92
  text sb_sep "—" @(800,52) size:22 #64748b z:92
  text sb_s2 "20" @(858,52) size:30 #f8fafc z:92
  text sb_p2 "K. TANAKA" @(978,52) size:22 #f8fafc z:92
  text sb_flag "CHAMPIONSHIP POINT · GAME 3" @(800,98) size:15 #fde047 z:92

  text radar_r "" @(445,255) size:30 #fde047 z:92 op:0
  text radar_l "" @(1155,255) size:30 #7dd3fc z:92 op:0
  circle hawkeye_ring @(1345,705) r:34 fill:none #4ade80 sw:5 op:0 z:48
  text in_badge "IN" @(1345,650) size:28 #4ade80 op:0 z:94

  // ── Hidden Aerodynamic Flight Paths (19 Consecutive Segments) ──
  path s01 @(965,565) @(805,522) @(640,580) smooth hidden
  path s02 @(640,580) @(760,260) @(1040,175) @(1270,445) smooth hidden
  path s03 @(1270,445) @(1010,480) @(495,595) smooth hidden
  path s04 @(495,595) @(740,210) @(1060,150) @(1295,435) smooth hidden
  path s05 @(1295,435) @(880,492) @(645,585) smooth hidden
  path s06 @(645,585) @(792,512) @(905,565) smooth hidden
  path s07 @(905,565) @(720,255) @(490,215) @(345,445) smooth hidden
  path s08 @(345,365) @(1120,625) bend:-24 hidden
  path s09 @(1120,625) @(810,502) @(465,498) smooth hidden
  path s10 @(465,498) @(805,492) @(1140,515) smooth hidden
  path s11 @(1140,515) @(800,496) @(515,522) smooth hidden
  path s12 @(515,522) @(790,500) @(935,588) smooth hidden
  path s13 @(935,588) @(800,536) @(695,580) smooth hidden
  path s14 @(695,580) @(920,235) @(1165,148) @(1315,425) smooth hidden
  path s15 @(1315,345) @(460,625) bend:-26 hidden
  path s16 @(460,625) @(710,230) @(1020,170) @(1245,445) smooth hidden
  path s17 @(1245,445) @(775,285) @(285,420) smooth hidden
  path s18 @(285,320) @(1295,695) bend:-18 hidden
  path s19 @(1295,695) @(1342,668) @(1382,708) smooth hidden

  // ── Continuous Rally Choreography (Smooth, Zero Voiceover) ──
  // 0.00s–2.00s: Pre-serve breathing tension
  at 0.0s: cam @(800,475) zoom:1.06 dur:1.8s ease:smooth | p1.arm_r rotate 26 dur:0.4s | p2.arm_r rotate -24 dur:0.4s | sb_flag pulse
  +0.4s: p1 move @(470,575) dur:0.35s ease:smooth | p2 move @(1065,570) dur:0.35s ease:smooth
  +0.4s: p1 move @(470,567) dur:0.35s ease:smooth | p2 move @(1065,562) dur:0.35s ease:smooth
  +0.4s: p1 move @(470,574) dur:0.35s ease:smooth | p2 move @(1065,568) dur:0.35s ease:smooth
  +0.4s: p1 move @(470,567) dur:0.35s ease:smooth | p2 move @(1065,562) dur:0.35s ease:smooth

  // Shot 1: Low backhand serve by Tanaka (2.00s → 3.10s)
  at 2.00s: shuttle follow s01 dur:1.10s ease:out orient trail | sh_bird move @(640,655) dur:1.10s ease:out | p2.arm_r rotate 8 dur:0.18s ease:out | sfx pop pitch:+1 | p1 move @(575,565) dur:0.75s ease:out | sh_p1 move @(575,653) dur:0.75s ease:out | p1.torso rotate 16 dur:0.5s | p1.arm_r rotate 34 dur:0.45s | cam @(760,485) zoom:1.10 dur:0.9s ease:smooth
  at 2.35s: p2 move @(1140,558) dur:0.70s ease:smooth | sh_p2 move @(1140,646) dur:0.70s ease:smooth

  // Shot 2: Deep net lift by Rossi (3.10s → 4.15s)
  at 3.10s: shuttle follow s02 dur:1.05s ease:smooth orient trail | sh_bird move @(1270,625) dur:1.05s ease:smooth | sh_bird scale 0.65 dur:0.5s | p1.arm_r rotate -28 dur:0.20s ease:snap | p1.torso rotate -4 dur:0.25s | fx ripple @(640,580) #f8fafc | sfx whoosh dur:0.28 bright:0.6 | p2 move @(1325,535) dur:0.95s ease:out | sh_p2 move @(1325,625) dur:0.95s ease:out | p2.arm_r rotate 36 dur:0.55s | cam @(910,455) zoom:1.04 dur:1.0s ease:smooth
  at 3.60s: sh_bird scale 1.05 dur:0.5s | p2 move @(1325,495) dur:0.45s ease:out | p2.torso rotate 10 dur:0.25s | p1 move @(445,585) dur:0.65s ease:smooth | sh_p1 move @(445,673) dur:0.65s ease:smooth

  // Shot 3: Tanaka half-smash (4.15s → 4.85s)
  at 4.15s: shuttle follow s03 dur:0.70s ease:linear orient trail | sh_bird move @(495,675) dur:0.70s ease:linear | p2.arm_r rotate -56 dur:0.14s ease:snap | p2.torso rotate -18 dur:0.18s | p2 move @(1305,540) dur:0.35s ease:in | fx burst @(1270,445) #38bdf8 | sfx impact weight:mid pitch:+2 | cam @(740,490) zoom:1.08 dur:0.65s ease:out | p1.torso rotate 22 dur:0.25s | p1.arm_r rotate 42 dur:0.28s

  // Shot 4: Rossi defensive high clear (4.85s → 6.00s)
  at 4.85s: shuttle follow s04 dur:1.15s ease:smooth orient trail | sh_bird move @(1295,640) dur:1.15s ease:smooth | sh_bird scale 0.60 dur:0.55s | p1.arm_r rotate -18 dur:0.20s ease:snap | p1.torso rotate 0 dur:0.30s | fx ripple @(495,595) #f8fafc | sfx pop pitch:+3 | p2 move @(1345,545) dur:0.85s ease:out | sh_p2 move @(1345,638) dur:0.85s ease:out | p2.arm_r rotate 38 dur:0.6s | cam @(875,450) zoom:1.02 dur:1.1s ease:smooth
  at 5.45s: sh_bird scale 1.05 dur:0.50s | p1 move @(530,565) dur:0.65s ease:smooth | sh_p1 move @(530,653) dur:0.65s ease:smooth

  // Shot 5: Tanaka disguised cross sliced drop (6.00s → 6.85s)
  at 6.00s: shuttle follow s05 dur:0.85s ease:out orient trail | sh_bird move @(645,620) dur:0.85s ease:out | p2.arm_r rotate -38 dur:0.18s ease:snap | fx ripple @(1295,435) #7dd3fc | sfx whoosh dur:0.22 bright:0.5 | p1 move @(575,540) dur:0.80s ease:out | sh_p1 move @(575,628) dur:0.80s ease:out | p1.torso rotate 26 dur:0.45s | p1.arm_r rotate 44 dur:0.4s | cam @(760,500) zoom:1.14 dur:0.8s ease:smooth
  at 6.30s: p2 move @(1010,552) dur:0.65s ease:out | sh_p2 move @(1010,640) dur:0.65s ease:out

  // Shot 6: Rossi tight net tumble (6.85s → 7.50s)
  at 6.85s: shuttle follow s06 dur:0.65s ease:smooth orient trail | sh_bird move @(905,632) dur:0.65s ease:smooth | p1.arm_r rotate 12 dur:0.18s ease:out | fx ripple @(645,585) #facc15 | sfx tick pitch:+4 | cam @(805,520) zoom:1.22 dur:0.6s ease:smooth | p2 move @(970,548) dur:0.58s ease:out | sh_p2 move @(970,636) dur:0.58s ease:out | p2.torso rotate -22 dur:0.35s | p2.arm_r rotate -40 dur:0.35s

  // Shot 7: Tanaka attacking lift high to Rossi backhand corner (7.50s → 8.55s)
  at 7.50s: shuttle follow s07 dur:1.05s ease:smooth orient trail | sh_bird move @(345,650) dur:1.05s ease:smooth | sh_bird scale 0.65 dur:0.5s | p2.arm_r rotate 20 dur:0.20s ease:snap | p2.torso rotate 0 dur:0.25s | fx ripple @(905,565) #38bdf8 | sfx pop pitch:+2 | p1 move @(285,555) dur:0.60s ease:out | sh_p1 move @(285,648) dur:0.60s ease:out | cam @(620,455) zoom:1.08 dur:0.95s ease:smooth
  // Rossi leaps HIGH into mid-air loading the jump smash!
  at 8.10s: sh_bird scale 1.05 dur:0.40s | p1 move @(275,432) dur:0.42s ease:out | p1.torso rotate -14 dur:0.22s | p1.arm_r rotate -48 dur:0.22s | p1.leg_l rotate 28 dur:0.2s | p1.leg_r rotate -24 dur:0.2s | p2 move @(1185,570) dur:0.6s ease:out | sh_p2 move @(1185,658) dur:0.6s ease:out | p2.torso rotate -16 dur:0.3s

  // Shot 8: THUNDEROUS JUMP SMASH #1 BY ROSSI (8.55s → 8.97s)
  at 8.55s: shuttle follow s08 dur:0.42s ease:linear orient trail | sh_bird move @(1120,665) dur:0.42s ease:linear | p1.arm_r rotate 64 dur:0.10s ease:snap | p1.torso rotate 22 dur:0.14s | p1 move @(290,565) dur:0.38s ease:in | p1.leg_l rotate 0 dur:0.25s | p1.leg_r rotate 0 dur:0.25s | fx burst @(345,365) #fde047 | sl_r fade 0.45 dur:0.06s | sfx mix(metal + sub) pitch:+2 @(345,365) | cam shake amp:12 dur:0.20s | radar_r label "372 KM/H" | radar_r fade 1 dur:0.06s
  at 8.75s: sl_r fade 0 dur:0.22s | cam @(860,490) zoom:1.10 dur:0.40s ease:out

  // Shot 9: Tanaka diving flat drive counter! (8.97s → 9.53s)
  at 8.97s: shuttle follow s09 dur:0.56s ease:linear orient trail | sh_bird move @(465,642) dur:0.56s ease:linear | p2.arm_r rotate -62 dur:0.10s ease:snap | p2.torso rotate -28 dur:0.14s | p2 move @(1195,585) dur:0.22s ease:out | fx burst @(1120,625) #38bdf8 | sfx impact weight:heavy pitch:+3 | radar_r fade 0 dur:0.30s | p1 move @(395,560) dur:0.48s ease:out | sh_p1 move @(395,648) dur:0.48s ease:out
  at 9.25s: p2 move @(1180,558) dur:0.28s ease:out | p2.torso rotate -4 dur:0.22s

  // Shot 10: Rossi counter drive (9.53s → 9.99s)
  at 9.53s: shuttle follow s10 dur:0.46s ease:linear orient trail | sh_bird move @(1140,652) dur:0.46s ease:linear | p1.arm_r rotate 42 dur:0.10s ease:snap | p1.torso rotate 16 dur:0.12s | fx ripple @(465,498) #ef4444 | sfx pop pitch:+4 | p2 move @(1205,556) dur:0.35s ease:out | sh_p2 move @(1205,644) dur:0.35s ease:out | cam shake amp:5 dur:0.12s

  // Shot 11: Tanaka rapid block-drive (9.99s → 10.44s)
  at 9.99s: shuttle follow s11 dur:0.45s ease:linear orient trail | sh_bird move @(515,648) dur:0.45s ease:linear | p2.arm_r rotate -40 dur:0.10s ease:snap | p2.torso rotate -14 dur:0.12s | fx ripple @(1140,515) #38bdf8 | sfx pop pitch:+5 | p1 move @(445,562) dur:0.35s ease:out | sh_p1 move @(445,650) dur:0.35s ease:out | cam shake amp:5 dur:0.12s

  // Shot 12: Rossi disguised soft drop (10.44s → 11.02s)
  at 10.44s: shuttle follow s12 dur:0.58s ease:smooth orient trail | sh_bird move @(935,645) dur:0.58s ease:smooth | p1.arm_r rotate 26 dur:0.14s ease:out | fx ripple @(515,522) #facc15 | sfx whoosh dur:0.20 bright:0.4 | p2 move @(1005,556) dur:0.56s ease:out | sh_p2 move @(1005,644) dur:0.56s ease:out | p2.torso rotate -26 dur:0.32s | cam @(805,525) zoom:1.30 dur:0.65s ease:smooth

  // Shot 13: Hairpin NET-CORD CLIP!! (11.02s → 11.70s)
  at 11.02s: shuttle follow s13 dur:0.68s ease:smooth orient trail | sh_bird move @(695,638) dur:0.68s ease:smooth | p2.arm_r rotate -24 dur:0.16s ease:out | p1 move @(615,550) dur:0.60s ease:out | sh_p1 move @(615,638) dur:0.60s ease:out | p1.torso rotate 24 dur:0.35s
  // Heart-stopping net-tape graze!
  at 11.35s: fx ripple @(800,536) #f8fafc | net_tape shake | sfx tick pitch:+7 | cam shake amp:4 dur:0.14s

  // Shot 14: Desperation deep lob by Rossi (11.70s → 12.85s)
  at 11.70s: shuttle follow s14 dur:1.15s ease:smooth orient trail | sh_bird move @(1315,630) dur:1.15s ease:smooth | sh_bird scale 0.60 dur:0.55s | p1.arm_r rotate -30 dur:0.20s ease:snap | fx ripple @(695,580) #f8fafc | sfx pop pitch:+3 | cam reset dur:0.75s ease:smooth | p2 move @(1355,535) dur:0.85s ease:out | sh_p2 move @(1355,628) dur:0.85s ease:out | p1 move @(400,575) dur:0.85s ease:smooth | sh_p1 move @(400,663) dur:0.85s ease:smooth
  // Tanaka jumps sky-high for the counter-smash!
  at 12.40s: sh_bird scale 1.05 dur:0.40s | p2 move @(1365,420) dur:0.42s ease:out | p2.torso rotate 16 dur:0.20s | p2.arm_r rotate 48 dur:0.22s | p2.leg_l rotate -26 dur:0.2s | p2.leg_r rotate 24 dur:0.2s

  // Shot 15: Full-power jump smash by Tanaka (12.85s → 13.31s)
  at 12.85s: shuttle follow s15 dur:0.46s ease:linear orient trail | sh_bird move @(460,670) dur:0.46s ease:linear | p2.arm_r rotate -64 dur:0.10s ease:snap | p2.torso rotate -22 dur:0.15s | p2 move @(1345,548) dur:0.40s ease:in | p2.leg_l rotate 0 dur:0.25s | p2.leg_r rotate 0 dur:0.25s | fx burst @(1315,345) #7dd3fc | sl_l fade 0.45 dur:0.06s | sfx mix(metal + sub) pitch:+1 @(1315,345) | cam shake amp:12 dur:0.22s | radar_l label "368 KM/H" | radar_l fade 1 dur:0.06s
  at 13.06s: sl_l fade 0 dur:0.22s

  // Shot 16: Miraculous diving scoop lift by Rossi (13.31s → 14.50s)
  at 13.31s: shuttle follow s16 dur:1.19s ease:smooth orient trail | sh_bird move @(1245,620) dur:1.19s ease:smooth | sh_bird scale 0.62 dur:0.55s | p1.torso rotate 34 dur:0.14s | p1.arm_r rotate 46 dur:0.14s | p1 move @(385,595) dur:0.18s ease:out | fx burst @(460,625) #f8fafc | sfx impact weight:mid pitch:+2 | radar_l fade 0 dur:0.28s
  at 13.70s: p1 move @(315,565) dur:0.70s ease:out | sh_p1 move @(315,653) dur:0.70s ease:out | p1.torso rotate -2 dur:0.35s | p2 move @(1295,540) dur:0.70s ease:out | sh_p2 move @(1295,628) dur:0.70s ease:out | p2.arm_r rotate 38 dur:0.4s

  // Shot 17: Tanaka punch clear pushing Rossi deep! (14.50s → 15.12s)
  at 14.50s: sh_bird scale 1.05 dur:0.4s | shuttle follow s17 dur:0.62s ease:out orient trail | sh_bird move @(285,620) dur:0.62s ease:out | p2.arm_r rotate -46 dur:0.12s ease:snap | sfx whoosh dur:0.24 bright:0.8 | p1 move @(215,535) dur:0.40s ease:out | sh_p1 move @(215,628) dur:0.40s ease:out | cam @(530,430) zoom:1.18 dur:0.52s ease:smooth
  // Rossi coils and LAUNCHES sky-high — MATCH POINT CLIMAX!
  at 14.78s: p1 move @(215,392) dur:0.32s ease:out | p1.torso rotate -18 dur:0.18s | p1.arm_r rotate -54 dur:0.18s | p1.leg_l rotate 34 dur:0.18s | p1.leg_r rotate -28 dur:0.18s | p2 move @(1140,565) dur:0.35s ease:out | sh_p2 move @(1140,653) dur:0.35s ease:out

  // Shot 18: CHAMPIONSHIP POINT LEAPING CROSS-COURT WINNER!! (15.12s → 15.56s)
  at 15.12s: shuttle follow s18 dur:0.44s ease:linear orient trail | sh_bird move @(1295,705) dur:0.44s ease:linear | p1.arm_r rotate 68 dur:0.09s ease:snap | p1.torso rotate 28 dur:0.14s | p1 move @(245,548) dur:0.42s ease:in | p1.leg_l rotate 0 dur:0.25s | p1.leg_r rotate 0 dur:0.25s | fx burst @(285,320) #fde047 | fx flash #fef08a | sl_r fade 0.65 dur:0.05s | sfx mix(metal + sub) pitch:+4 @(285,320) | cam shake amp:18 dur:0.34s | radar_r label "398 KM/H" | radar_r fade 1 dur:0.05s
  // Tanaka dives full-stretch hopelessly short!
  at 15.18s: p2 move @(1220,618) dur:0.35s ease:out | p2.torso rotate -42 dur:0.20s | p2.arm_r rotate -50 dur:0.20s | cam @(1080,560) zoom:1.18 dur:0.42s ease:out
  at 15.38s: sl_r fade 0 dur:0.22s

  // Shot 19: Shuttle clips the white chalk corner line — IN!! (15.56s → 16.04s)
  at 15.56s: shuttle follow s19 dur:0.48s ease:out orient | sh_bird move @(1382,720) dur:0.48s ease:out | fx burst @(1295,695) #f8fafc | fx ripple @(1295,695) #4ade80 | sfx impact weight:heavy pitch:-1 | hawkeye_ring fade 1 dur:0.15s | hawkeye_ring pulse | in_badge fade 1 dur:0.18s | in_badge pop ease:spring

  // 16.04s–21.50s: Score flips 21→22, Champion Celebration & Arena Confetti!
  at 16.15s: sb_s1 label "22" | sb_s1 pop ease:spring | sb_flag label "GAME, SET & MATCH · V. ROSSI" | sb_flag color #4ade80 | sb_flag pop | radar_r fade 0 dur:0.3s | sfx chime pitch:+5 | sfx swell dur:1.8
  at 16.40s: fx confetti @(800,180) #facc15 | fx confetti @(520,220) #ef4444 | fx confetti @(1080,220) #38bdf8 | cam reset dur:1.4s ease:smooth
  // Rossi drops to triumphant celebration; Tanaka stands up nodding in respect
  at 16.55s: p1 move @(370,560) dur:0.75s ease:out | sh_p1 move @(370,648) dur:0.75s ease:out | p1.torso rotate -10 dur:0.35s | p1.arm_r rotate -48 dur:0.25s | p1.arm_l rotate 50 dur:0.25s
  at 17.20s: p2 move @(1215,575) dur:0.80s ease:out | sh_p2 move @(1215,663) dur:0.80s ease:out | p2.torso rotate 0 dur:0.4s | p2.arm_r rotate 10 dur:0.4s
  at 18.20s: p1 move @(370,545) dur:0.24s ease:out | p1.arm_r rotate -56 dur:0.2s | fx confetti @(800,160) #4ade80
  at 18.45s: p1 move @(370,562) dur:0.24s ease:in
  at 19.60s: cam @(800,480) zoom:1.05 dur:1.8s ease:smooth

```


```motion
# Why Speed Trades Off With Turning Grip
theme modern-dark | backdrop slate | stroke clean | grade kurzgesagt | light 315 | coords px | transition slide | ratio 16:9 | hud off | music wonder | ambient warm

scene "The Paradox"
  def race_car
    // Oriented facing RIGHT (+x) so follow-path `orient` steers cleanly
    group wheel_fl pivot:(24,-22)
      rect tyre_fl 24,-22 w:17 h:8 #0f172a flat
      rect tread_fl 24,-22 w:11 h:2 #334155 flat
    end
    group wheel_fr pivot:(24,22)
      rect tyre_fr 24,22 w:17 h:8 #0f172a flat
      rect tread_fr 24,22 w:11 h:2 #334155 flat
    end
    rect wheel_rl -24,-22 w:19 h:10 #0f172a flat
    rect wheel_rr -24,22 w:19 h:10 #0f172a flat
    // Front & rear aero wings
    path fwing "M38,-23 L46,-20 L46,20 L38,23 Z" #f8fafc
    path rwing "M-47,-24 L-36,-24 L-36,24 L-47,24 Z" #0f172a
    // Main fuselage shell
    path chassis "M-38,-14 L-12,-18 L18,-13 L43,-5 L47,0 L43,5 L18,13 L-12,18 L-38,14 Z" #ef4444
    path stripe "M-36,-4 L42,-2 L42,2 L-36,4 Z" #f8fafc op:0.88 flat
    path cockpit "M-14,-8 L10,-7 L12,0 L10,7 L-14,8 Z" #0ea5e9 gloss
    circle helmet -4,0 r:5 #facc15
    rect taillight -46,0 w:3 h:7 #ef4444 flat
  end

  // Curved asphalt corner heading down-right
  path kerb_out @(0,312) @(640,312) @(1140,365) @(1520,625) smooth w:24 #dc2626 op:0.85 layer:bg z:2
  path kerb_in @(0,548) @(600,548) @(1005,595) @(1295,785) smooth w:24 #f8fafc op:0.78 layer:bg z:2
  path asphalt @(0,430) @(620,430) @(1070,480) @(1410,715) smooth w:220 #1e293b layer:bg z:3
  path centerline @(0,430) @(620,430) @(1070,480) @(1410,715) smooth style:dotted w:4 #94a3b8 op:0.55 layer:bg z:4

  speedlines rush @(800,430) dir:left count:22 #cbd5e1 speed:2.0 op:0.20 layer:bg z:5

  kinetic hook "ONE BUDGET. TWO JOBS." @(800,145) size:66 #fde047 z:30
  shape car use:race_car @(190,430) w:130 h:68 shadow z:20

  // Two competing perpendicular force arrows at the corner entry
  path vec_fwd @(630,430) @(835,430) sharp style:glow w:7 #38bdf8 arrow op:0 z:25
  path vec_turn @(630,430) @(630,625) sharp style:glow w:7 #facc15 arrow op:0 z:25
  text lbl_f "100% Forward" @(750,390) size:26 #38bdf8 op:0 z:26
  text lbl_t "100% Steering" @(515,610) size:26 #facc15 op:0 z:26
  text ask_txt "Can a tyre give ==100% of both== at once?" @(1175,245) size:28 #f8fafc maxw:520 op:0 z:26

  beat "You blast toward a tight hairpin at full throttle."
    @0%:   hook pop ease:spring | car move @(630,430) dur:75% ease:out
    @75%:  rush fade 0 dur:25%

  beat "Now you demand 100% forward thrust and 100% turning grip at the exact same instant."
    @0%:   car.wheel_fl rotate 28 dur:0.35s ease:out | car.wheel_fr rotate 28 dur:0.35s ease:out
    @15%:  vec_fwd fade 1 dur:0.2s | vec_fwd draw dur:0.45s | lbl_f fade 1 dur:0.25s | sfx pop pitch:+1
    @50%:  vec_turn fade 1 dur:0.2s | vec_turn draw dur:0.45s | lbl_t fade 1 dur:0.25s | sfx pop pitch:+3
    @80%:  ask_txt pop

  quiz "If a tyre can handle 100% forward force OR 100% steering force, what happens when you ask for both?" explain:"Perpendicular forces combine by Pythagoras: √(100² + 100²) ≈ 141%. That blows past the tyre's single grip limit and triggers a slide."
    A: You get 100% acceleration and 100% turning
    B*: Total demand hits ~141% and grip snaps into a slide
    C: Forward thrust completely cancels steering

scene "One Single Grip Budget" transition:slide
  // Contact patch & traction circle centred at (410,430), radius 200px = 100%
  circle patch_bg @(410,430) r:200 #0f172a op:0.88 flat z:5
  ring grip_ring @(410,430) w:400 h:400 #22c55e sw:5 z:8
  line ax_h @(185,430) to:@(635,430) #475569 sw:2 dashed z:6
  line ax_v @(410,205) to:@(410,655) #475569 sw:2 dashed z:6
  rect contact_patch @(410,430) w:28 h:46 #334155 stroke:#94a3b8 z:10

  text ring_title "THE TRACTION CIRCLE (μN)" @(410,118) size:25 #4ade80 z:15
  text lbl_fwd_ax "Forward (+F_long)" @(410,185) size:21 #38bdf8 z:15
  text lbl_lat_ax "Steering (+F_lat)" @(728,430) size:21 #facc15 maxw:180 z:15

  // Force vectors radiating from contact patch (410,430)
  path v_fwd @(410,430) @(410,230) sharp style:glow w:7 #38bdf8 arrow op:0 z:18
  path v_lat @(410,430) @(610,430) sharp style:glow w:7 #facc15 arrow op:0 z:18
  line guide_top @(410,230) to:@(610,230) #94a3b8 sw:2 dashed op:0 z:14
  line guide_side @(610,430) to:@(610,230) #94a3b8 sw:2 dashed op:0 z:14
  path v_diag @(410,430) @(610,230) sharp style:glow w:8 #ef4444 arrow op:0 z:20
  text out_lbl "141% — SLIDE!" @(672,202) size:26 #ef4444 op:0 z:22

  board b_budget @(1180,415) w:640 h:490 title:"One Budget, Two Axes" align-eq
    F_total = sqrt(F_long^2 + F_lat^2) <= mu·N
    100% fwd only:  sqrt(1^2 + 0^2) = 1.00
    100% turn only: sqrt(0^2 + 1^2) = 1.00
    Both at 100%:   sqrt(1^2 + 1^2) = 1.41

  text slip_note "Past peak slip angle (~6°–10°), elastic rubber tears into kinetic sliding — grip actually drops." @(410,705) size:20 #fca5a5 maxw:620 op:0 z:22

  beat "A tyre doesn't carry two separate grip tanks—it shares one single friction limit, μN, drawn as a circle."
    @0%:   grip_ring draw dur:0.8s | contact_patch pop ease:spring
    @45%:  b_budget write 1 dur:0.9s | b_budget varcolor mu #4ade80

  beat "Spend 100% accelerating in a straight line, and the arrow reaches the rim safely."
    @0%:   v_fwd fade 1 dur:0.15s | v_fwd draw dur:0.55s | sfx pop pitch:+2
    @45%:  b_budget write 2 dur:0.75s

  beat "Spend 100% steering around a corner instead, and you sit right on the rim again."
    @0%:   v_fwd fade 0.25 dur:0.35s | v_lat fade 1 dur:0.15s | v_lat draw dur:0.55s | sfx pop pitch:+3
    @45%:  b_budget write 3 dur:0.75s

  beat "Ask for both at once, and perpendicular vectors add by Pythagoras to √2 ≈ ==141%==—punching straight out of the circle."
    @0%:   v_fwd fade 1 dur:0.25s | guide_top fade 1 dur:0.3s | guide_side fade 1 dur:0.3s
    @30%:  v_diag fade 1 dur:0.1s | v_diag draw dur:0.45s | b_budget write 4 dur:0.85s | b_budget circle 4 "1.41" #ef4444
    @65%:  fx burst @(610,230) #ef4444 | cam shake amp:10 dur:0.3s | out_lbl pop ease:spring | sfx impact weight:heavy

  beat "Once rubber stretches past roughly 6° to 10° of slip angle, static grip snaps into kinetic sliding—so you understeer or spin out."
    @0%:   slip_note pop ease:smooth | grip_ring color #ef4444 dur:0.4s
    @55%:  grip_ring color #22c55e dur:0.6s

scene "Real Corner: 15% vs 60%" transition:slide
  // Persistent circle position for smooth continuity
  circle patch_bg @(410,430) r:200 #0f172a op:0.88 flat z:5
  ring grip_ring @(410,430) w:400 h:400 #22c55e sw:5 z:8
  line ax_h @(185,430) to:@(635,430) #475569 sw:2 dashed z:6
  line ax_v @(410,205) to:@(410,655) #475569 sw:2 dashed z:6
  rect contact_patch @(410,430) w:28 h:46 #334155 stroke:#94a3b8 z:10

  text ring_title "CORNERING TRADE-OFF" @(410,118) size:25 #4ade80 z:15
  text lbl_fwd_ax "Forward (+F_long)" @(410,185) size:21 #38bdf8 z:15
  text lbl_lat_ax "Steering (+F_lat)" @(728,430) size:21 #facc15 maxw:180 z:15

  // 1) 15% fwd (30px up) + 95% turn (190px right) = 192.4px = 96.2% (SAFE)
  path v_safe15 @(410,430) @(600,400) sharp style:glow w:7 #22c55e arrow op:0 z:20
  text t_safe15 "96.2% ✓" @(668,386) size:24 #4ade80 op:0 z:22

  // 2) 60% fwd (120px up) + 95% turn (190px right) = 224.7px = 112.4% (SKID)
  path v_over60 @(410,430) @(600,310) sharp style:glow w:7 #ef4444 arrow op:0 z:20
  text t_over60 "112.4% ✗" @(678,288) size:24 #ef4444 op:0 z:22

  // 3) Exact 3-4-5 triangle: 60% fwd (120px up) + 80% turn (160px right) = 200px = 100%
  line tri_lat @(410,430) to:@(570,430) #facc15 sw:4 dashed op:0 z:16
  line tri_fwd @(570,430) to:@(570,310) #38bdf8 sw:4 dashed op:0 z:16
  path v_345 @(410,430) @(570,310) sharp style:glow w:8 #facc15 arrow op:0 z:21
  text lbl_80 "80%" @(490,460) size:22 #facc15 op:0 z:22
  text lbl_60 "60%" @(605,375) size:22 #38bdf8 op:0 z:22

  board b_split @(1180,415) w:640 h:490 title:"Three Real Demands" align-eq
    15% + 95%: sqrt(0.15^2 + 0.95^2) = 96.2%
    60% + 95%: sqrt(0.60^2 + 0.95^2) = 112.4%
    60% + 80%: sqrt(0.60^2 + 0.80^2) = 100.0%

  text rule_txt "To accelerate harder out of a corner, you must unwind the wheel first." @(410,705) size:21 #e2e8f0 maxw:620 op:0 z:22

  beat "Around a steady corner, light ~15% maintenance throttle just beats air drag, leaving room for 95% turning grip—96.2% total, safely inside."
    @0%:   v_safe15 fade 1 dur:0.15s | v_safe15 draw dur:0.55s | t_safe15 pop | sfx pop pitch:+3
    @40%:  b_split write 1 dur:0.85s | b_split boxline 1 #22c55e

  beat "Mash the throttle to 60% without unwinding the wheel, and total demand rockets to ==112.4%==—straight past the rim."
    @0%:   v_safe15 fade 0.2 dur:0.3s | v_over60 fade 1 dur:0.15s | v_over60 draw dur:0.5s
    @40%:  b_split write 2 dur:0.85s | b_split cancel 2 "112.4%" #ef4444
    @65%:  t_over60 pop | fx burst @(600,310) #ef4444 | cam shake amp:8 dur:0.25s | sfx impact weight:mid

  beat "Drop your turning ask to 80%, and the classic 3–4–5 right triangle lands dead on the 100% rim. That's the trade."
    @0%:   v_over60 fade 0.15 dur:0.3s | t_over60 fade 0.2 dur:0.3s
    @15%:  tri_lat fade 1 dur:0.35s | lbl_80 fade 1 dur:0.25s | tri_fwd fade 1 dur:0.35s | lbl_60 fade 1 dur:0.25s
    @45%:  v_345 fade 1 dur:0.15s | v_345 draw dur:0.5s | b_split write 3 dur:0.85s | b_split boxline 3 #facc15
    @80%:  rule_txt pop ease:smooth

scene "The Speed Trap: v²" transition:slide
  def race_car
    group wheel_fl pivot:(24,-22)
      rect tyre_fl 24,-22 w:17 h:8 #0f172a flat
    end
    group wheel_fr pivot:(24,22)
      rect tyre_fr 24,22 w:17 h:8 #0f172a flat
    end
    rect wheel_rl -24,-22 w:19 h:10 #0f172a flat
    rect wheel_rr -24,22 w:19 h:10 #0f172a flat
    path fwing "M38,-23 L46,-20 L46,20 L38,23 Z" #f8fafc
    path rwing "M-47,-24 L-36,-24 L-36,24 L-47,24 Z" #0f172a
    path chassis "M-38,-14 L-12,-18 L18,-13 L43,-5 L47,0 L43,5 L18,13 L-12,18 L-38,14 Z" #ef4444
    path cockpit "M-14,-8 L10,-7 L12,0 L10,7 L-14,8 Z" #0ea5e9 gloss
  end

  def race_car_green
    rect wheel_fl 24,-22 w:17 h:8 #0f172a flat
    rect wheel_fr 24,22 w:17 h:8 #0f172a flat
    rect wheel_rl -24,-22 w:19 h:10 #0f172a flat
    rect wheel_rr -24,22 w:19 h:10 #0f172a flat
    path fwing "M38,-23 L46,-20 L46,20 L38,23 Z" #f8fafc
    path rwing "M-47,-24 L-36,-24 L-36,24 L-47,24 Z" #0f172a
    path chassis "M-38,-14 L-12,-18 L18,-13 L43,-5 L47,0 L43,5 L18,13 L-12,18 L-38,14 Z" #22c55e
    path cockpit "M-14,-8 L10,-7 L12,0 L10,7 L-14,8 Z" #0f172a gloss
  end

  // Corner geometry + gravel runoff on left half
  rect gravel @(660,340) w:210 h:260 #451a03 op:0.65 stroke:#78350f z:2
  text gr_lbl "GRAVEL" @(690,245) size:17 #fdba74 z:4
  path corner_road @(120,280) @(420,280) @(565,425) @(575,650) smooth w:170 #1e293b z:5
  path p_slow @(120,280) @(420,280) @(565,425) @(575,650) smooth style:glow w:5 #22c55e z:8
  path p_fast @(120,280) @(455,280) @(630,320) @(720,415) smooth style:glow w:5 #ef4444 z:8

  shape car_ok use:race_car_green @(140,280) w:82 h:44 shadow z:15
  shape car_over use:race_car @(140,280) w:82 h:44 op:0 shadow z:16
  text corner_hdr "SAME CORNER RADIUS (r)" @(410,140) size:24 #e2e8f0 z:18

  board b_speed @(1175,285) w:630 h:250 title:"Why Speed Bites Back" align-eq
    F_lat = frac(m·v^2, r)
    v -> 2·v   ==>   F_lat -> 4×

  bar bar_1x "Speed = 1×" 0..100 @(1175,515) w:540 h:52 #22c55e
  bar bar_2x "Speed = 2×" 0..100 @(1175,615) w:540 h:52 #ef4444
  text cap_note "Grip limit stays at 100%. ==Doubling speed quadruples== sideways demand." @(1175,705) size:21 #fde047 maxw:580 op:0 z:22

  beat "Even if you lift off the throttle completely, high speed swallows the circle by itself."
    @0%:   b_speed write 1 dur:0.8s | bar_1x set 25 dur:0.7s | bar_2x set 25 dur:0.7s
    @30%:  car_ok follow p_slow dur:2.0s ease:linear orient trail | sfx whoosh dur:0.5

  beat "Sideways turning force scales with speed squared: double your speed around the same corner, and you need ==4× the grip==."
    @0%:   b_speed write 2 dur:0.85s | b_speed circle 2 "4×" #ef4444
    @30%:  car_over fade 1 dur:0.15s | car_over follow p_fast dur:1.0s ease:out orient trail | bar_2x set 100 dur:0.9s
    @65%:  fx burst @(720,415) #ef4444 | cam shake amp:10 dur:0.3s | sfx impact weight:heavy | cap_note pop

scene "How Engineers Grow the Circle" transition:slide
  // Starts smaller (w:300 = r:150px) so the exact same red vector spills outside!
  circle grow_bg @(450,425) r:150 #0f172a op:0.85 flat z:4
  ring grip_ring @(450,425) w:300 h:300 #ef4444 sw:5 z:8
  rect contact_patch @(450,425) w:24 h:40 #334155 stroke:#94a3b8 z:10
  // Fixed demand vector: dx=140, dy=-105 -> length = 175px
  path vec_old @(450,425) @(590,320) sharp style:glow w:8 #facc15 arrow z:15

  text ring_state "Road Car Limit (Small Circle)" @(450,695) size:24 #f87171 z:18
  text dem_lbl "Same Corner Demand" @(642,292) size:20 #facc15 maxw:160 z:18

  board b_grow @(1175,415) w:630 h:420 title:"Growing F_max = μN" align-eq
    F_max = mu · N
    Slicks  ->  mu ↑  (more rubber grip)
    Wings   ->  N ↑   (downforce load)
    One circle — just much wider

  beat "You can't turn one circle into two separate 100% budgets. Engineers cheat by making the whole circle bigger."
    @0%:   b_grow write 1 dur:0.75s | vec_old pulse | fx burst @(590,320) #ef4444

  beat "Soft racing slicks raise μ, giving rubber more interlocking surface contact against the tarmac."
    @0%:   grip_ring scale 1.22 dur:0.85s ease:out | grow_bg scale 1.22 dur:0.85s ease:out | grip_ring color #facc15 dur:0.5s
    @25%:  b_grow write 2 dur:0.8s | ring_state label "Slicks: Higher μ" | ring_state color #facc15 | sfx chime pitch:+2

  beat "Aerodynamic wings add downforce, raising N without adding weight—so that exact same turn now sits comfortably inside."
    @0%:   grip_ring scale 1.50 dur:0.9s ease:spring | grow_bg scale 1.50 dur:0.9s ease:spring | grip_ring color #22c55e dur:0.5s
    @25%:  b_grow write 3 dur:0.8s | ring_state label "Slicks + Downforce: Massive Margin" | ring_state color #4ade80 | sfx chime pitch:+5
    @70%:  b_grow write 4 dur:0.75s | b_grow boxline 4 #22c55e

scene "Interactive Traction Lab" transition:fade
  var fwd = 0.15
  slider fwd "Forward Force Demand" 0..0.95 step:0.05
  stage split-proof

  plot trade "Max Lateral Grip vs Forward Force" in:left w:620 h:440 #38bdf8 fn:sqrt(1-x^2) x:0..1 y:0..1.15 tangent:fwd borderless

  text lab_hdr "LIVE TRACTION-CIRCLE CURVE" @(1150,185) size:22 #94a3b8 z:12
  text r_fwd "Forward Force:  {fwd*100:.0f}%" @(1150,275) size:35 #38bdf8 z:12
  text r_lat "Max Turning Left:  {sqrt(1-fwd^2)*100:.1f}%" @(1150,355) size:35 #22c55e z:12
  text r_dem "With 95% Cornering:  {sqrt(fwd^2+0.9025)*100:.1f}% Total" @(1150,450) size:29 #fde047 z:12
  text r_tip "Between 0% and 20% forward force, the circle top is nearly flat—gentle throttle costs only ~2% turning grip." @(1150,560) size:22 #e2e8f0 maxw:580 z:12
  text r_tip2 "Push past 60% throttle, and the slope plunges off a cliff. Drag the slider below to test it." @(1150,655) size:22 #f87171 maxw:580 z:12

  beat "Here is the payoff hidden inside the circle's shape: near zero forward force, the tangent is almost completely flat."
    @0%:   trade draw dur:1.0s | lab_hdr pop

  beat "So ~15% maintenance throttle barely steals ~1% turning grip. Climb past 60% forward thrust, though, and turning capacity plunges."
    @0%:   fwd animate 0.60 dur:1.5s ease:smooth | sfx tick pitch:+2
    @52%:  fwd animate 0.90 dur:1.3s ease:smooth | sfx impact weight:light

  beat "That's why fast drivers unwind the wheel before planting their foot. Drag the slider yourself to feel the trade-off."
    @0%:   fwd animate 0.15 dur:1.4s ease:smooth | r_tip2 pop ease:smooth

```