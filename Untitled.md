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
