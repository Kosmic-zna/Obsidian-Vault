# 🧪 CHM015: General Chemistry — Lesson 1 Reviewer

## 🔬 1.1 The Nature of Chemistry

### 📖 Foundational Concepts

* ⤷ **Chemistry**: The science of [[#^def-matter|matter]], examining its composition, structure, properties, chemical reactions, and energetics. ^def-chemistry
  * ↳ **Core Activities of Chemists**: Devising experiments, interpreting empirical data, and synthesising new substances.
* ⤷ **Matter**: Any physical entity that ==possesses [[#^def-mass|mass]] and occupies space ([[#^def-volume|volume]])==. ^def-matter

### 🔍 Macroscopic vs. Microscopic Perspectives

* ⤷ **Macroscopic World**: Phenomena and properties directly observable to the naked eye (e.g., water in a lake, hardware durability, electrical current). ^def-macroscopic
* ⤷ **Microscopic World**: The sub-visual realm composed of [[#^def-atom|atoms]], [[#^def-molecule|molecules]], and [[#⚛️ The Three Subatomic Particles|subatomic particles]] too small to observe directly. ^def-microscopic

> [!tip] 💡 Intuition: The Causal Direction
> ==Microscopic behaviour dictates macroscopic reality== ($\text{Microscopic Chemistry} \rightarrow \text{Macroscopic Properties}$). You cannot understand why a processor overheats or conducts electricity without understanding how [[#🔋 3.4 Chemical Bonds & Noble Gas Stability|atoms bond]] and [[#⚛️ The Three Subatomic Particles|electrons]] move beneath the surface.

### 💻 Chemistry in Computer Science & Hardware

* ⤷ **Semiconductors**: The atomic structure of **silicon** governs how it acts as a [[#🧱 2.5 Metals, Nonmetals, & Metalloids|semiconductor]].
* ⤷ **Electrical Current**: Macroscopic current is driven by the microscopic movement of [[#⚛️ The Three Subatomic Particles|electrons]].
* ⤷ **Circuit Components**: [[#🔋 3.4 Chemical Bonds & Noble Gas Stability|Atomic bonding]] and spatial arrangement dictate the creation of **conductors, insulators, and transistors**.
* ⤷ **System Performance**: Chemical reactions and materials science govern **battery capacity, heat dissipation, and chip durability**.
* ⤷ **Emerging Frontiers**: Chemistry underpins **nanotechnology, quantum computing, biotechnology, bioinformatics, and materials science**.

---

## 📏 1.2 Standards of Measurement

### ⚖️ Why Standards Matter

* ⤷ **Universal Communication**: Allows scientists and engineers globally to interpret data identically.
* ⤷ **Accuracy & Comparability**: Ensures measurements are reproducible and verifiable across laboratories.
* ⤷ **Safety & Commerce**: Underpins manufacturing tolerances, public safety, and international trade.

### 🔢 Scientific Notation

* ⤷ **Definition**: A compact method for expressing exceedingly large or small numbers in the canonical form: 
  $$N \times 10^{n}$$
^def-scientific-notation
  * ↳ **Coefficient ($N$)**: A decimal number strictly between $1$ and $10$ ($1 \le N < 10$), with the decimal point placed immediately after the ==**first nonzero digit**==.
  * ↳ **Exponent ($n$)**: An integer indicating how many places the decimal point shifted.
    * Moving the decimal **left** (large numbers $> 1$) $\rightarrow$ ==**Positive exponent** ($+$)==.
    * Moving the decimal **right** (small numbers $< 1$) $\rightarrow$ ==**Negative exponent** ($-$)==.

> [!example] 🧪 Scientific Notation Worked Drills
> * **Convert $0.000423$**: Shift decimal 4 places right $\rightarrow$ $4.23 \times 10^{-4}$
> * **Convert $353,000$ (to 3 sig figs)**: Shift decimal 5 places left $\rightarrow$ $3.53 \times 10^{5}$

### 🎯 Measurement, Uncertainty, and Significant Figures

* ⤷ **Measurement**: A quantitative observation requiring ==both a **numerical value** and a **unit**== (e.g., $50\text{ kilometers}$). A measurement without a unit is meaningless. ^def-measurement
* ⤷ **Measurement Uncertainty**: Every analog instrument reading requires human estimation between scale markings. ^def-measurement-uncertainty
  * ↳ **Rule of Recording**: ==Record all certain digits plus one estimated digit at the end.==
  * ↳ **Instrument Precision Example**:
    * Thermometer marked every $1^\circ\text{C}$ $\rightarrow$ estimate to $0.1^\circ\text{C}$ (e.g., $24.3 \pm 0.1^\circ\text{C}$).
    * Thermometer marked every $0.1^\circ\text{C}$ $\rightarrow$ estimate to $0.01^\circ\text{C}$ (e.g., $24.32 \pm 0.01^\circ\text{C}$).
* ⤷ **Significant Figures (Sig Figs)**: All digits in a [[#^def-measurement|measurement]] known with certainty plus the first uncertain (estimated) digit. ^def-sig-figs

#### 🔢 Rules for Counting Significant Figures
1. **Nonzero Digits**: Always significant (e.g., $3.2\text{ in}$ has 2 sig figs).
2. **Exact Numbers**: Defined counts or exact conversion equivalents have ==infinite ($\infty$) sig figs== and zero uncertainty (e.g., $12\text{ inches} = 1\text{ foot}$; $103\text{ people}$). ^def-exact-numbers
3. **Captive (Sandwiched) Zeroes**: Zeroes between nonzero digits are ==always significant== (e.g., $75.04$ has 4 sig figs).
4. **Trailing Zeroes WITH a Decimal Point**: Zeroes at the end of a number after a decimal point are ==always significant== (e.g., $32.410$ has 5 sig figs; $19.0000$ has 6 sig figs).
5. **Leading Zeroes**: Zeroes appearing before the first nonzero digit are ==never significant==—they act purely as placeholders (e.g., $0.00321$ has 3 sig figs; $0.0005650850$ has 7 sig figs). ^rule-leading-zeroes
6. **Trailing Zeroes WITHOUT a Decimal Point**: Ambiguous and treated as ==not significant== (e.g., $6920$ has 3 sig figs). *Use [[#🔢 Scientific Notation|scientific notation]] to remove ambiguity.*

### ⛳ Accuracy vs. Precision

| Dimension | Definition | Core Requirement / Indicator | Golfer Analogy |
| :--- | :--- | :--- | :--- |
| **Accuracy** | How close a measurement is to the ==true or accepted reference value==. | Requires proper instrument calibration against a standard. | Balls land directly inside or right next to the hole. |
| **Precision** | How closely repeated measurements ==agree with one another==. | Reflected by tighter clustering and a higher number of sig figs. | Balls cluster tightly together in one spot (even if far from the hole). |

^def-accuracy-precision

### 🧮 Rounding & Significant Figures in Calculations

* ⤷ **Rounding Rules**: Inspect the first digit immediately to the right of the last retained digit: ^rule-rounding
  * ↳ **If $< 5$**: Drop extra digits; keep the retained digit unchanged ($53.2305 \rightarrow 53.2$).
  * ↳ **If $\ge 5$**: Drop extra digits; increase the retained digit by $1$ ($11.789 \rightarrow 11.8$).
* ⤷ **Multiplication & Division Rule**: The final result must contain the ==same number of [[#^def-sig-figs|significant figures]] as the [[#^def-measurement|measurement]] with the fewest sig figs==. ^rule-sigfig-mult-div
  > → *Example*: $10.54 \text{ (4 sf)} \times 31.4 \text{ (3 sf)} \times 16.987 \text{ (5 sf)} = 5620 = 5.62 \times 10^{3} \text{ (3 sf)}$
  > → *Example*: $\frac{635.4 \text{ (4 sf)} \times 0.0045 \text{ (2 sf)}}{2.3589 \text{ (5 sf)}} = 1.21213... \rightarrow 1.2 \text{ (2 sf)}$
* ⤷ **Addition & Subtraction Rule**: The final result must have the ==same number of decimal places as the quantity with the fewest decimal places==. ^rule-sigfig-add-sub
  > → *Example*: $12.9753 \text{ (4 dp)} + 319.5 \text{ (1 dp)} + 4.398 \text{ (3 dp)} = 336.8733 \rightarrow 336.9 \text{ (1 dp)}$
  > → *Example*: $397 \text{ (0 dp)} - 273.15 \text{ (2 dp)} = 123.85 \rightarrow 124 \text{ (0 dp)}$

> [!warning] ⚠️ Multi-Step Mixed Operations Trap
> When combining addition/subtraction with multiplication/division (e.g., $\frac{12.18 - 5.2}{10.1}$):
> 1. **Subtract first** using [[#^rule-sigfig-add-sub|decimal-place rules]]: $12.18 - 5.2 = 6.98 \rightarrow 7.0$ (1 decimal place = **2 sig figs**).
> 2. **Divide second** using [[#^rule-sigfig-mult-div|sig-fig rules]]: $\frac{6.98}{10.1} = 0.69109 \rightarrow 0.69$ (**2 sig figs**).

---

## 🌐 The Metric System (SI) & Dimensional Analysis

### 📊 Base SI Units

| Physical Quantity | SI Unit Name | Symbol |
| :--- | :--- | :--- |
| **Length** | Meter | $\text{m}$ |
| **Mass** | Kilogram | $\text{kg}$ |
| **Temperature** | Kelvin | $\text{K}$ |
| **Time** | Second | $\text{s}$ |
| **Amount of Substance** | Mole | $\text{mol}$ |
| **Electric Current** | Ampere | $\text{A}$ |

^ref-base-si-units

### 🪜 Metric Prefixes (Powers of 10)

| Prefix | Symbol | Numerical Multiplier | Power of 10 | Prefix | Symbol | Numerical Multiplier | Power of 10 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **giga** | $\text{G}$ | $1,000,000,000$ | $10^{9}$ | **deci** | $\text{d}$ | $0.1$ | $10^{-1}$ |
| **mega** | $\text{M}$ | $1,000,000$ | $10^{6}$ | **centi** | $\text{c}$ | $0.01$ | $10^{-2}$ |
| **kilo** | $\text{k}$ | $1,000$ | $10^{3}$ | **milli** | $\text{m}$ | $0.001$ | $10^{-3}$ |
| **hecto** | $\text{h}$ | $100$ | $10^{2}$ | **micro** | $\mu$ | $0.000001$ | $10^{-6}$ |
| **deka** | $\text{da}$ | $10$ | $10^{1}$ | **nano** | $\text{n}$ | $0.000000001$ | $10^{-9}$ |
| *(base)* | — | $1$ | $10^{0}$ | **pico** | $\text{p}$ | $0.000000000001$ | $10^{-12}$ |
| | | | | **femto** | $\text{f}$ | $0.000000000000001$ | $10^{-15}$ |

^ref-metric-prefixes

### 🔄 Dimensional Analysis (Factor-Label Method)

* ⤷ **Dimensional Analysis**: A systematic problem-solving technique that converts one unit into another using [[#^def-conversion-factor|conversion factors]]. ^def-dimensional-analysis
* ⤷ **Conversion Factor**: A fraction expressing two equivalent quantities in different units (equal to $1$). ^def-conversion-factor
  * ↳ **Alignment Rule**: Place the ==unwanted unit in the denominator== to cancel it out, and the ==desired unit in the numerator==. 
    $$\text{Given Unit} \times \frac{\text{Desired Unit}}{\text{Given Unit}} = \text{Desired Unit}$$
  ^rule-alignment
* ⤷ **Key Bridge Conversions (Metric $\leftrightarrow$ English)**: ^ref-bridge-conversions
  * **Length**: ==$1\text{ in} = 2.54\text{ cm}$== ([[#^def-exact-numbers|exact]]) $\mid$ $1\text{ m} = 100\text{ cm} = 1000\text{ mm}$ $\mid$ $1\text{ km} = 1000\text{ m}$
  * **Mass**: $1\text{ kg} = 2.2046\text{ lb}$ (Lecture lists $2.2015\text{ lb}$) $\mid$ $1\text{ kg} = 1000\text{ g}$
  * **Volume**: $1\text{ L} = 1000\text{ mL} = 1000\text{ cm}^3$ $\mid$ ==$1\text{ mL} = 1\text{ cm}^3$== $\mid$ $1\text{ L} = 1.057\text{ qt}$

> [!bug] 🚨 Lecture Material Discrepancies
> 1. **Mass Conversion Typo**: The lecture table states $1\text{ kg} = 2.2015\text{ lbs}$. The true physical standard is ==$1\text{ kg} \approx 2.2046\text{ lbs}$== (or $2.205\text{ lbs}$). Keep $2.2015$ in mind in case an automated quiz key pulls directly from the slide text.
> 2. **Flower Percent Arithmetic Error**: The flower example sums $25 + 33 + 22 = 75$ total flowers (yielding $\frac{25}{75} = 33\%$). The actual sum is $25 + 33 + 22 = 80$, which yields $\frac{25}{80} \times 100\% = 31.25\%$.

> [!warning] ⚠️ Cubed / Squared Unit Trap
> When converting cubic volumes (such as $\text{in}^3 \rightarrow \text{cm}^3$), ==you must cube both the number and the unit== in the [[#^def-conversion-factor|conversion factor]]:
> $$52.8\text{ in}^3 \times \left(\frac{2.54\text{ cm}}{1\text{ in}}\right)^3 = 52.8\text{ in}^3 \times \frac{16.387\text{ cm}^3}{1\text{ in}^3} = 865\text{ cm}^3$$

^trap-cubed-units

---

## 🧪 Core Physical Quantities & Formulas

### ⚖️ Mass vs. Weight & Volume

* ⤷ **Mass**: The amount of [[#^def-matter|matter]] in an object; ==constant everywhere in the universe==; measured with a **balance** (SI unit: $\text{kg}$). ^def-mass
* ⤷ **Weight**: The gravitational force acting on an object; ==varies with local gravity==; measured with a **spring scale**. ^def-weight
* ⤷ **Volume**: The three-dimensional space occupied by [[#^def-matter|matter]] (SI unit: $\text{m}^3$; common lab units: $\text{L}$, $\text{mL}$, $\text{cm}^3$). ^def-volume
  * ↳ **Laboratory Glassware**: Graduated cylinder, volumetric flask, buret, pipet, and syringe.

### 🥧 Percentage & Mass Percent

* ⤷ **General Percent**: 
  $$\text{Percent} = \left(\frac{\text{Parts}}{\text{Total Parts}}\right) \times 100\%$$^def-general-percent
* ⤷ **Mass Percent**:
  $$\text{Mass Percent} = \left(\frac{\text{Mass of Part}}{\text{Total Mass of Whole}}\right) \times 100\%$$
^def-mass-percent
  > → *Example*: $14.00\text{ g Ni} + 7.64\text{ g O} = 21.64\text{ g total}$ $\rightarrow$ $\%\text{ Ni} = \frac{14.00}{21.64} \times 100\% = 64.7\% \approx 65\%\text{ Ni}$ and $35\%\text{ O}$.

### 🌡️ Temperature & Heat

* ⤷ **Thermal Energy**: Kinetic energy arising from the random motion of particles within [[#^def-matter|matter]]. ^def-thermal-energy
* ⤷ **Temperature**: A measure of the ==intensity== of [[#^def-thermal-energy|thermal energy]] (how hot or cold a system is); SI unit is **Kelvin ($\text{K}$)**. ^def-temperature
* ⤷ **Heat**: The ==transfer/flow== of [[#^def-thermal-energy|thermal energy]] from a region of higher [[#^def-temperature|temperature]] to lower temperature. ^def-heat
* ⤷ **Scale Benchmarks ($\text{H}_2\text{O}$)**: ^ref-scale-benchmarks
  * **Freezing Point**: $0^\circ\text{C} = 32^\circ\text{F} = 273.15\text{ K}$
  * **Boiling Point**: $100^\circ\text{C} = 212^\circ\text{F} = 373.15\text{ K}$
  * **Absolute Zero**: ==$0\text{ K} = -273.15^\circ\text{C}$== (lowest theoretically possible temperature). ^def-absolute-zero
* ⤷ **Conversion Formulas**: ^formula-temp-conversions
  $$\text{K} = ^\circ\text{C} + 273.15$$
  $$^\circ\text{F} = \frac{9}{5}(^\circ\text{C}) + 32 \quad \Longleftrightarrow \quad ^\circ\text{C} = \frac{5}{9}(^\circ\text{F} - 32)$$

### 🧱 Density & Specific Gravity

* ⤷ **Density ($d$)**: The ratio of a substance's [[#^def-mass|mass]] to its occupied [[#^def-volume|volume]] at a specified [[#^def-temperature|temperature]]: ^def-density
  $$d = \frac{\text{mass}}{\text{volume}} = \frac{m}{V}$$
  * ↳ **Standard Units**: $\text{g/mL}$ or $\text{g/cm}^3$ for solids and liquids; $\text{g/L}$ for gases.
  * ↳ **Temperature Dependence**: Because [[#^def-volume|volume]] expands or contracts with [[#^def-temperature|temperature]], density shifts slightly with temperature (e.g., $\text{H}_2\text{O}$ is $1.0\text{ g/mL}$ at $4^\circ\text{C}$, dropping to $0.97\text{ g/mL}$ at $80^\circ\text{C}$).
  * ↳ **Water Displacement**: For irregular solids submerged in water, ==$V_{\text{object}} = V_{\text{final}} - V_{\text{initial}}$==. ^def-water-displacement
* ⤷ **Specific Gravity ($\text{sp gr}$)**: The ==unitless ratio== comparing the [[#^def-density|density]] of a substance to the density of water at the same [[#^def-temperature|temperature]]: ^def-specific-gravity
  $$\text{Specific Gravity} = \frac{d_{\text{substance}}}{d_{\text{water}}}$$

---

## 🎯 Practice Problem Bank: Representative Archetypes & Intuitive Walkthroughs

### 1️⃣ Scientific Notation & Rounding

> [!example] 🧪 Problem 1 — Rounding Small Decimals into Scientific Notation
> **Question**: Round $0.00564458$ to four significant figures and express using scientific notation.
> * A. $5.64 \times 10^{-2}$
> * B. $5.000 \times 10^{-3}$
> * C. $5.645 \times 10^{-4}$
> * D. $0.56446$
> * E. $5.645 \times 10^{-3}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option E — $5.645 \times 10^{-3}$==**
>
> 1. **Ignore placeholder zeroes**: The [[#^rule-leading-zeroes|leading zeroes]] in $0.00564458$ merely show how small the number is; they carry zero measurement precision. Start counting at the first nonzero digit (`5`).
> 2. **Slice at 4 sig figs**: Keep the first four real digits: `5`, `6`, `4`, `4`. Look immediately next door at the 5th digit (`5`). Because [[#^rule-rounding|5]], round the fourth digit up from `4` to `5` $\rightarrow$ $0.005645$.
> 3. **Slide the decimal point**: Move the decimal point **3 places to the right** so it sits immediately after the `5` ($5.645$). Moving right means the original number was smaller than $1$, which gives a negative exponent ($10^{-3}$) (see [[#^def-scientific-notation|Scientific Notation]]).

---

### 2️⃣ Counting Significant Figures (All Zero Types Combined)

> [!example] 🧪 Problem 2 — Auditing Leading, Captive, and Trailing Zeroes
> **Question**: How many significant figures are in $0.0005650850$?
> * A. $7$
> * B. $8$
> * C. $9$
> * D. $10$
> * E. $11$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option A — $7$==**
>
> * Think of [[#^def-sig-figs|significant figures]] as digits that required an actual measuring instrument to read rather than empty padding (see [[#🔢 Rules for Counting Significant Figures|Sig-Fig Rules]]):
> * **Leading zeroes (`0.000`)**: Not significant ($0$ digits). Even if you convert this number into smaller units (like micrometers), those zeroes vanish.
> * **Nonzero digits (`5`, `6`, `5`, `8`, `5`)**: Always significant ($5$ digits).
> * **Captive zero (`0` trapped between `5` and `8`)**: Significant ($1$ digit)—you cannot skip over a middle digit.
> * **Trailing zero after the decimal (`0` at the far right)**: Significant ($1$ digit). Nobody writes an extra zero at the end of a decimal unless the instrument actually measured zero at that level of precision.
> * **Total**: $5 + 1 + 1 = 7$ significant figures.

---

### 3️⃣ Mixed Operations (Subtraction + Division Sig-Fig Shift)

> [!example] 🧪 Problem 3 — Switching Rules Mid-Calculation
> **Question**: Round the following calculation to the correct number of significant figures:
> $$\frac{12.18 - 5.2}{10.1}$$
> * a. $0.69109$
> * b. $0.70$
> * c. $0.693$
> * d. $0.69$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option d — $0.69$==**
>
> * **The Catch**: [[#^rule-sigfig-add-sub|Addition/subtraction]] cares about **decimal places**, whereas [[#^rule-sigfig-mult-div|multiplication/division]] cares about **total sig figs**. When a problem mixes both, you must resolve the top subtraction first to see how many sig figs survive into the division.
> 1. **Top Subtraction**: $12.18 \text{ (2 decimal places)} - 5.2 \text{ (1 decimal place)} = 6.98$. Under subtraction rules, the result is only trustworthy to **1 decimal place** ($7.0$), which gives it **2 significant figures**. *(Keep $6.98$ in your calculator to avoid rounding early, but tag it mentally as a 2-sig-fig number.)*
> 2. **Bottom Division**: $\frac{6.98 \text{ (2 sig figs)}}{10.1 \text{ (3 sig figs)}} = 0.691089...$
> 3. **Final Round**: Limited by the **2 sig figs** from the numerator, round $0.691089...$ to **$0.69$**.

---

### 4️⃣ Multi-Step Linear Dimensional Analysis

> [!example] 🧪 Problem 4 — Chaining English-to-Metric Conversion Factors
> **Question**: How many meters are in $5\text{ yards}$?
> * a. $9.14$
> * b. $457$
> * c. $45.7$
> * d. $4.57$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option d — $4.57\text{ m}$==**
>
> * Build a domino chain of [[#^def-conversion-factor|conversion factors]] ([[#^def-dimensional-analysis|dimensional analysis]]) where every unwanted unit sits in the denominator so it cancels diagonally against the numerator before it ([[#^rule-alignment|Alignment Rule]]):
>   $$\text{yards} \rightarrow \text{inches} \rightarrow \text{centimeters} \rightarrow \text{meters}$$
> * Execute the chain using [[#^ref-bridge-conversions|bridge conversions]]:
>   $$5\text{ yd} \times \frac{36\text{ in}}{1\text{ yd}} \times \frac{2.54\text{ cm}}{1\text{ in}} \times \frac{1\text{ m}}{100\text{ cm}} = 4.572\text{ m} \rightarrow 4.57\text{ m}$$
> * *(Sanity check: A yard is slightly shorter than a meter—about $0.914\text{ m}$—so $5\text{ yards}$ must be a little under $5\text{ meters}$. Only $4.57$ passes the common-sense test.)*

---

### 5️⃣ 3D Volume Dimensional Analysis (Cubing Conversion Factors)

> [!example] 🧪 Problem 5 — Scaling Length into Three-Dimensional Volume
> **Question**: How many milliliters are in a cube with sides measuring $13.1\text{ inches}$ each?
> * a. $3690$
> * b. $3.69$
> * c. $369$
> * d. $3.69 \times 10^{4}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option d — $3.69 \times 10^{4}\text{ mL}$==**
>
> * **The Catch**: $1\text{ inch} = 2.54\text{ cm}$ applies to a **1D line**. A cube spans three perpendicular directions (length $\times$ width $\times$ height), so you must apply the $2.54$ scaling factor **three times** ($2.54^3 = 16.387$; see [[#^trap-cubed-units|Cubed Unit Trap]]).
> 1. **Find volume in cubic inches**:
>    $$V = 13.1\text{ in} \times 13.1\text{ in} \times 13.1\text{ in} = 2248.091\text{ in}^3 \quad (\text{or } 2.25 \times 10^3\text{ in}^3 \text{ to 3 sig figs})$$
> 2. **Convert $\text{in}^3 \rightarrow \text{cm}^3 \rightarrow \text{mL}$**:
>    $$2.25 \times 10^3\text{ in}^3 \times \left(\frac{2.54\text{ cm}}{1\text{ in}}\right)^3 \times \frac{1\text{ mL}}{1\text{ cm}^3} = 36,871\text{ mL} \rightarrow 3.69 \times 10^{4}\text{ mL}$$
> * *(Note: Keeping unrounded $2248.091\text{ in}^3$ gives $3.68 \times 10^4\text{ mL}$, whereas rounding the intermediate volume to $2.25 \times 10^3\text{ in}^3$ gives $3.69 \times 10^4\text{ mL}$ as listed in the lecture key.)*

---

### 6️⃣ Mass Percent Composition

> [!example] 🧪 Problem 6 — Finding Part-to-Whole Ratios
> **Question**: A sample of nickel oxide is composed of $14.00\text{ g}$ nickel and $7.64\text{ g}$ oxygen. Calculate the percentage of nickel and oxygen.
> * a. $14\%\ \text{O},\ 7.64\%\ \text{Ni}$
> * b. $65\%\ \text{O},\ 35\%\ \text{Ni}$
> * c. $35\%\ \text{O},\ 65\%\ \text{Ni}$
> * d. $53\%\ \text{O},\ 47\%\ \text{Ni}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option c — $35\%\ \text{O},\ 65\%\ \text{Ni}$==**
>
> 1. **Sum the parts into the whole**: A [[#^def-mass-percent|mass percentage]] always divides a slice by the **entire pie**, not by the other slice:
>    $$\text{Total Mass} = 14.00\text{ g Ni} + 7.64\text{ g O} = 21.64\text{ g}$$
> 2. **Compute each fraction**:
>    $$\%\text{ Ni} = \frac{14.00\text{ g}}{21.64\text{ g}} \times 100\% = 64.7\% \approx 65\%$$
>    $$\%\text{ O} = \frac{7.64\text{ g}}{21.64\text{ g}} \times 100\% = 35.3\% \approx 35\%$$
> * *(Sanity check: Because $14.00\text{ g}$ is roughly double $7.64\text{ g}$, nickel must make up roughly two-thirds of the sample—immediately eliminating options a, b, and d.)*

---

### 7️⃣ Temperature Scale Conversion ($^\circ\text{F} \rightarrow ^\circ\text{C}$)

> [!example] 🧪 Problem 7 — Removing Offset Before Rescaling
> **Question**: What is the temperature if $98.6\text{ degrees Fahrenheit}$ is converted to degrees Celsius?
> * a. $37$
> * b. $371$
> * c. $210$
> * d. $175$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option a — $37^\circ\text{C}$==**
>
> * Fahrenheit has two quirks compared to Celsius: its zero-point is shifted up by $32^\circ$ at freezing, and each Fahrenheit degree is smaller ($\frac{5}{9}$ of a Celsius degree). To reverse it, strip off the $32^\circ$ head start first, then shrink the remaining degrees (see [[#^formula-temp-conversions|Conversion Formulas]]):
>   $$^\circ\text{C} = \frac{5}{9}(^\circ\text{F} - 32) = \frac{5}{9}(98.6 - 32) = \frac{5}{9}(66.6) = 37.0^\circ\text{C}$$
> * *(Anchor fact: ==$98.6^\circ\text{F} = 37.0^\circ\text{C}$== is standard human body temperature—worth memorising as an instant benchmark.)*

---

### 8️⃣ Water Displacement & Density

> [!example] 🧪 Problem 8 — Measuring Irregular Volume via Displacement
> **Question**: A sample of zinc metal ($\text{density} = 7.14\text{ g cm}^{-3}$) was submerged in a graduated cylinder containing water. The water level rose from $162.5\text{ cm}^3$ to $186.0\text{ cm}^3$ when the sample was submerged. How many grams did the sample weigh?
> * A. $1.16 \times 10^{3}\text{ g}$
> * B. $1.33 \times 10^{3}\text{ g}$
> * C. $23.5\text{ g}$
> * D. $1.68 \times 10^{2}\text{ g}$
> * E. $3.29\text{ g}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option D — $1.68 \times 10^{2}\text{ g}$==**
>
> 1. **Find the metal's volume**: A solid object submerged in water pushes aside an exact volume of water equal to its own bulk ([[#^def-water-displacement|Water Displacement]]):
>    $$V_{\text{Zn}} = 186.0\text{ cm}^3 - 162.5\text{ cm}^3 = 23.5\text{ cm}^3$$
> 2. **Use density as a conversion factor**: Every $1\text{ cm}^3$ of zinc weighs $7.14\text{ g}$ ([[#^def-density|Density]]), so multiply to cancel $\text{cm}^3$:
>    $$m = 23.5\text{ cm}^3 \times \frac{7.14\text{ g}}{1\text{ cm}^3} = 167.79\text{ g} \rightarrow 1.68 \times 10^{2}\text{ g}$$

---

### 9️⃣ Specific Gravity & Multi-Unit Scaling (Capstone Problem)

> [!example] 🧪 Problem 9 — Combining Specific Gravity with Cubic Meter Conversions
> **Question**: Liquid hydrogen has a specific gravity of $7.08 \times 10^{-2}$. If the density of water is $1.05\text{ g/cm}^3$ at the same temperature, what is the mass of hydrogen in a tank having a volume of $36.9\text{ m}^3$?
> * A. $7.43 \times 10^{-2}\text{ g}$
> * B. $2.74\text{ g}$
> * C. $274\text{ g}$
> * D. $2.74 \times 10^{6}\text{ g}$
> * E. $2.61 \times 10^{6}\text{ g}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option D — $2.74 \times 10^{6}\text{ g}$==**
>
> 1. **Convert specific gravity into real density**: [[#^def-specific-gravity|Specific gravity]] is just a multiplier telling you how heavy a fluid is compared to water ($0.0708$ times as dense as water):
>    $$d_{\text{H}_2} = (7.08 \times 10^{-2}) \times 1.05\text{ g/cm}^3 = 0.07434\text{ g/cm}^3$$
> 2. **Match the volume units ($\text{m}^3 \rightarrow \text{cm}^3$)**: Density is in $\text{cm}^3$, while the tank is in $\text{m}^3$. Because $1\text{ m} = 100\text{ cm}$, a cubic meter holds $100 \times 100 \times 100 = 10^6\text{ cm}^3$ ([[#^trap-cubed-units|Cubed Unit Trap]]):
>    $$V = 36.9\text{ m}^3 \times \frac{10^6\text{ cm}^3}{1\text{ m}^3} = 3.69 \times 10^7\text{ cm}^3$$
> 3. **Multiply volume by density**:
>    $$m = (3.69 \times 10^7\text{ cm}^3) \times 0.07434\frac{\text{g}}{\text{cm}^3} = 2,743,146\text{ g} \rightarrow 2.74 \times 10^{6}\text{ g}$$

---
# ⚛️ CHM015: General Chemistry — Lesson 2 Reviewer (Components of Matter)

## 🔬 2.1 Atomic Theory & Subatomic Structure

### 📖 Core Foundations

* ⤷ **Atomic Theory**: The foundational scientific model stating that all chemical substances and [[#^def-macroscopic|macroscopic]] [[#^def-matter|matter]] are composed of tiny, [[#^def-microscopic|submicroscopic]] particles called [[#^def-atom|atoms]]. ^def-atomic-theory
* ⤷ **Atom**: The ==smallest unit of a given [[#^def-element|element]] that retains all chemical properties== and characteristic behaviour of that element. ^def-atom
  * ↳ **Subatomic Caveat**: Atoms themselves are built from smaller subatomic particles, but isolated protons, neutrons, and electrons do ==**not** exhibit the chemical properties of the element==.
* ⤷ **Element**: A fundamental [[#^def-pure-substance|pure substance]] that ==cannot be broken down into simpler substances by ordinary chemical means==. ^def-element
  * ↳ **Origin**: Can occur naturally in the environment or be synthesised artificially in laboratories.

### ⚛️ The Three Subatomic Particles

![Atomic Structure Diagram showing Protons, Neutrons, and Electrons](https://upload.wikimedia.org/wikipedia/commons/d/d8/Atom_diagram.png)

| Particle | Symbol | Location | Relative Charge | Actual Mass ($\text{g}$) | Primary Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Electron** | $e^-$ | Orbiting outside nucleus | $-1$ | $9.110 \times 10^{-28}$ | Governs ==chemical bonding, electricity, and atomic volume== |
| **Proton** | $p^+$ | Inside dense nucleus | $+1$ | $1.673 \times 10^{-24}$ | ==Defines the element's identity ($Z$)== |
| **Neutron** | $n^0$ | Inside dense nucleus | $0$ | $1.675 \times 10^{-24}$ | Stabilises the nucleus and ==determines isotope mass== |

^ref-subatomic-particles

> [!tip] 💡 Intuition: The Electrostatic Tug-of-War
>
> * **Attraction** between positively charged protons ($+$) and negatively charged electrons ($-$) keeps electrons bound around the nucleus.
> * **Repulsion** between negatively charged electrons ($-$ vs. $-$) forces them to spread out, giving the atom its overall three-dimensional volume.
> * **Electrical Neutrality**: In any neutral atom, ==the number of protons equals the number of electrons== ($\text{protons} = \text{electrons}$).

---

## 🏷️ 2.2 Atomic Notation & Isotopes

### 🔢 Identifying Numbers & Symbols

* ⤷ **Atomic Number ($Z$)**: The exact number of ==**protons**== in an [[#^def-atom|atom's]] nucleus. ^def-atomic-number
  * ↳ **Unique Fingerprint**: Every atom of a given [[#^def-element|element]] possesses the exact same atomic number ($Z = \text{number of protons}$). ==Changing $Z$ changes the element itself.==
* ⤷ **Mass Number ($A$)**: The total count of heavy nucleons (==protons plus neutrons==) inside the nucleus: ^def-mass-number
  $$A = (\text{number of protons}) + (\text{number of neutrons}) = Z + N$$
* ⤷ **Isotopes**: Atoms of the ==**same element** (identical [[#^def-atomic-number|Z]], same protons)== that possess ==**different masses** (different neutrons, $N$)==. ^def-isotopes
  * ↳ *Example*: Carbon isotopes $\text{C-11}$ ($6p, 5n$), $\text{C-12}$ ($6p, 6n$), $\text{C-13}$ ($6p, 7n$), and $\text{C-14}$ ($6p, 8n$).
* ⤷ **Standard Isotopic Notation**:
  $${}_{Z}^{A}X$$ ^def-isotopic-notation
  * $X$ = Chemical element symbol
  * $A$ = [[#^def-mass-number|Mass number]] (superscript, ==top-left==)
  * $Z$ = [[#^def-atomic-number|Atomic number]] (subscript, ==bottom-left==)

> [!example] 🧪 Quick Isotopic Symbol Drills
>
> * **Hydrogen-2** ($Z = 1$, $A = 2$) $\rightarrow$ ${}_{1}^{2}\text{H}$
> * **Helium-4** ($Z = 2$, $A = 4$) $\rightarrow$ ${}_{2}^{4}\text{He}$
> * **Uranium-235** ($Z = 92$, $A = 235$) $\rightarrow$ ${}_{92}^{235}\text{U}$

---

## 🌍 2.3 Elements in Nature & Planetary Abundance

### 🌡️ Physical States at Room Temperature ($25^\circ\text{C}$)

* ⤷ **Total Known Elements**: **118** known elements total; **88** occur naturally on Earth.
* ⤷ **Liquids (Only 2)**: ==**Bromine** ($\text{Br}_2$) and **Mercury** ($\text{Hg}$)==.
* ⤷ **Gases (11 Elements)**:
  * ↳ **Diatomic Gases (5)**: ==Hydrogen ($\text{H}_2$), Nitrogen ($\text{N}_2$), Oxygen ($\text{O}_2$), Fluorine ($\text{F}_2$), and Chlorine ($\text{Cl}_2$)==.
  * ↳ **Monatomic Noble Gases (6)**: Helium ($\text{He}$), Neon ($\text{Ne}$), Argon ($\text{Ar}$), Krypton ($\text{Kr}$), Xenon ($\text{Xe}$), and Radon ($\text{Rn}$).
* ⤷ **Solids**: All remaining elements are solids at room temperature.

### 🏔️ Earth's Crust, Oceans, & Atmosphere Abundance

* ⤷ **Core Takeaway**: Just **10 elements** account for nearly **99%** of the combined mass of the Earth's crust, seawater, and atmosphere.
* ⤷ **Top 5 Most Abundant Elements (Mass Percent)**:
  1. ==**Oxygen ($\text{O}$)**: $49.2\%$==
  2. ==**Silicon ($\text{Si}$)**: $25.7\%$==
  3. **Aluminium ($\text{Al}$)**: $7.5\%$
  4. **Iron ($\text{Fe}$)**: $4.7\%$
  5. **Calcium ($\text{Ca}$)**: $3.4\%$
     *(Followed by Sodium $2.6\%$, Potassium $2.4\%$, Magnesium $1.9\%$, Hydrogen $0.9\%$, and Titanium $0.6\%$.)*

---

## 🗺️ 2.4 Architecture of the Periodic Table

![Periodic Table of the Elements](https://thumb.wikimedia.org/wikipedia/commons/thumb/4/4d/Periodic_table_large.svg/3840px-Periodic_table_large.svg.png?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=thumbnail)

### 🏛️ Structural Divisions

* ⤷ **Periods**: The ==**7 horizontal rows**== of the periodic table. ^def-periods
* ⤷ **Groups (Families)**: The ==**vertical columns**== of elements sharing similar chemical behaviours. ^def-groups
  * ↳ **Representative / Main Group Elements (`A` Groups)**: The taller columns on the left and right edges (`1A` through `8A`, or IUPAC Groups `1–2` and `13–18`).
  * ↳ **Transition Elements (`B` Groups)**: The shorter central block of metals (`3B` through `2B`, Groups `3–12`) starting in **Period 4**. Notice that columns `8, 9, and 10` all share the `8B` designation.
  * ↳ **Inner Transition Elements**: The two detached rows placed at the bottom to keep the table compact (Lanthanides and Actinides).

### 👨‍👩‍👧‍👦 Key Chemical Families

| Family / Block | Location | Typical Ion Charge | Defining Characteristics & Reactions |
| :--- | :--- | :--- | :--- |
| **Alkali Metals** | Group `1A` (except $\text{H}$) | ==$+1$== | Soft, ==**very reactive** metals==; react with oxygen to form water-soluble compounds yielding strongly caustic/alkaline solutions (e.g., $\text{Na}_2\text{O}$). |
| **Alkaline Earth Metals** | Group `2A` | ==$+2$== | Reactive metals; form strongly alkaline oxides (e.g., $\text{MgO}$), though many compounds are poorly soluble in water. |
| **Transition Metals** | Center (`B` groups, Rows 4–7) | ==Variable ($+1$ to $+7$)== | All are metals; characteristically form multiple stable cation charges (e.g., $\text{Fe}^{2+}/\text{Fe}^{3+}$, $\text{Cu}^{+}/\text{Cu}^{2+}$, $\text{Mn}^{2+}$ to $\text{Mn}^{7+}$). |
| **Inner Transition** | Bottom rows (`58–71`, `90–103`) | $+2$ and $+3$ | **Lanthanides** ($Z = 58\text{–}71$) and **Actinides** ($Z = 90\text{–}103$). ==All actinides are radioactive.== |
| **Halogens** | Group `7A` | ==$-1$== | Reactive nonmetals existing as ==**diatomic molecules**== across all three states: 2 gases ($\text{F}_2, \text{Cl}_2$), 1 liquid ($\text{Br}_2$), 2 solids ($\text{I}_2, \text{At}_2$). Form $-1$ halide salts with alkali metals ($\text{NaCl}, \text{NaBr}$). |
| **Noble Gases** | Group `8A` | ==$0$ (None)== | ==**Inert**, monatomic gases== ($\text{He}, \text{Ne}, \text{Ar}$); virtually unreactive and do not normally form ions. |

^ref-chemical-families

---

## 🧱 2.5 Metals, Nonmetals, & Metalloids

### 📊 Three Broad Elemental Categories

| Property | Metals (Left & Center) | Nonmetals (Upper Right + $\text{H}$) | Metalloids (Diagonal Staircase) |
| :--- | :--- | :--- | :--- |
| **State at Room Temp** | Solids (except liquid $\text{Hg}$) | Gases, 1 liquid ($\text{Br}_2$), or brittle solids | Solids |
| **Appearance (Lustre)** | **Shiny / Lustrous** | Dull / Not shiny | Variable (often metallic sheen) |
| **Conductivity** | ==**Good conductors**== of heat & electricity | ==**Poor conductors** (insulators)== | ==**Semiconductors**== (intermediate conductivity) |
| **Mechanical Traits** | ==**Malleable**== (hammered into sheets) & ==**ductile**== (drawn into wires) | Brittle when solid; non-ductile | Brittle; intermediate mechanical traits |
| **Melting Point & Density** | Generally **high** | Fairly **low** | Intermediate |
| **Bonding Behaviour** | Combine readily with nonmetals; rarely with other metals | Combine with metals (ionic) and other nonmetals (molecular) | Form covalent networks and doped electronic junctions |
| **Key Examples** | $\text{Na}, \text{Fe}, \text{Cu}, \text{Au}, \text{Pb}$ | $\text{C}, \text{N}, \text{O}, \text{S}, \text{Cl}$ | $\text{B}, \text{Si}, \text{Ge}, \text{As}, \text{Sb}, \text{Te}, \text{Po}, \text{At}$ |

^ref-elemental-categories

> [!tip] 💡 Intuition: Why Metalloids Power Computing
> Metalloids sit directly along the diagonal boundary separating metals from nonmetals (running from Boron to Astatine). Because ==**Silicon ($\text{Si}$)** and **Germanium ($\text{Ge}$)**== sit right on this fence, engineers can chemically dope them to switch between insulating and conducting states—forming the physical basis of every transistor and microchip.

---

## 📈 2.6 Periodic Trends

![Periodic Trends Diagram showing Atomic Radius, Ionization Energy, and Electronegativity](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fe/Periodic_trends.svg/1280px-Periodic_trends.svg.png)

### 🧭 Master Directional Trends

| Periodic Property | Definition | Left $\rightarrow$ Right (Across a Period) | Top $\rightarrow$ Bottom (Down a Group) |
| :--- | :--- | :--- | :--- |
| **Atomic Radius** | Physical size of the atom (distance from nucleus to outer electron shell) | ==**Decreases**== ($\leftarrow$ increases left) | ==**Increases**== ($\downarrow$) |
| **Electronegativity** | Tendency of an atom to attract shared electrons in a chemical bond | ==**Increases**== ($\rightarrow$) | ==**Decreases**== ($\uparrow$ increases up) |
| **Ionization Energy** | Energy required to remove an electron from a neutral gaseous atom | ==**Increases**== ($\rightarrow$) | ==**Decreases**== ($\uparrow$ increases up) |

^def-periodic-trends

> [!tip] 💡 Intuition: The Physics Behind the Arrows
>
> 1. **Why Atomic Radius Shrinks Left $\rightarrow$ Right**: Moving across the same row adds protons to the nucleus and electrons to the **same** outer shell. Stronger positive nuclear pull reels the outer electron cloud inward, tightening the atom. Moving down a column adds entire new electron shells, making atoms larger.
> 2. **Why Electronegativity & Ionization Energy Rise Left $\rightarrow$ Right**: Smaller atoms on the upper right (like Fluorine) hold their outer electrons close to a strong positive nucleus—making it hard to rip an electron away (**high ionization energy**) and giving them a strong pull on neighbouring electrons (**high electronegativity**). Conversely, large alkali metals on the bottom left have loosely held outer electrons (**low ionization energy**), so they easily lose electrons to become [[#^def-cation|cations]] ($+$).

---

## 🎯 Practice Problem Bank & Intuitive Walkthroughs

### 1️⃣ Reading Isotopic Notation

> [!example] 🧪 Problem 1 — Counting Subatomic Particles from Symbol
> **Question**: An atom of ${}_{82}^{206}\text{Pb}$ has \_____ protons, \_____ neutrons, and \_____ electrons.
>
> * A. $82,\ 206,\ 124$
> * B. $124,\ 206,\ 124$
> * C. $124,\ 124,\ 124$
> * D. $82,\ 124,\ 82$
> * E. $82,\ 124,\ 124$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> ==**Correct Answer: Option D — $82,\ 124,\ 82$**==
>
> 1. **Protons ($Z$)**: Look at the bottom-left subscript ($82$). That is the [[#^def-atomic-number|atomic number]], so there are $82$ **protons**.
> 2. **Neutrons ($A - Z$)**: The top-left superscript ($206$) is the [[#^def-mass-number|mass number]] (combined mass of protons and neutrons). Subtract the $82$ protons to leave only neutrons: $206 - 82 = \mathbf{124\text{ neutrons}}$.
> 3. **Electrons**: Because no overall charge is written on the symbol, the atom is neutral—meaning negative electrons must exactly balance positive protons ($82$ **electrons**).

### 2️⃣ Building Isotopic Symbols from Particle Counts

> [!example] 🧪 Problem 2 — Constructing the Symbol from Counts
> **Question**: What is the correct symbol for an element that has $27$ protons, $33$ neutrons, and $27$ electrons?
>
> * A. ${}_{30}^{27}\text{Co}$
> * B. ${}_{27}^{33}\text{Co}$
> * C. ${}_{27}^{60}\text{Nd}$
> * D. ${}_{27}^{30}\text{Nd}$
> * E. ${}_{27}^{60}\text{Co}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> ==**Correct Answer: Option E — ${}_{27}^{60}\text{Co}$**==
>
> 1. **Identify the Element ($Z = 27$)**: Proton count dictates identity ([[#^def-atomic-number|Atomic Number]]). Element $27$ on the periodic table is **Cobalt ($\text{Co}$)** (eliminating Neodymium, $\text{Nd}$, which is $Z = 60$).
> 2. **Calculate Mass Number ($A$)**: Add protons and neutrons together ([[#^def-mass-number|Mass Number]]): $27 + 33 = \mathbf{60}$.
> 3. **Assemble**: Place mass number $60$ on top and atomic number $27$ on the bottom ([[#^def-isotopic-notation|Standard Isotopic Notation]]): ${}_{27}^{60}\text{Co}$.

### 3️⃣ Subatomic Particle Table Completion (Learning Check)

> [!example] 🧪 Problem 3 — Solving Missing Isotopic Table Rows
> **Question**: Fill in the blanks for the three neutral atoms given in the lecture table:
> * **Row 1**: Symbol ${}_{53}^{131}\text{I}$ $\rightarrow$ Protons = ?, Neutrons = ?, Electrons = ?, Mass Number = ?
> * **Row 2**: Symbol ${}_{35}^{81}\text{Br}$ $\rightarrow$ Protons = ?, Neutrons = ?, Electrons = ?, Mass Number = ?
> * **Row 3**: Protons = $29$, Neutrons = $36$, Electrons = $29$ $\rightarrow$ Isotopic Symbol = ?, Mass Number = ?

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> | Isotopic Symbol | Protons ($Z$) | Neutrons ($A - Z$) | Electrons ($= Z$) | Mass Number ($A$) |
> | :--- | :--- | :--- | :--- | :--- |
> | ${}_{53}^{131}\text{I}$ | $53$ | $78$ ($131 - 53$) | $53$ | $131$ |
> | ${}_{35}^{81}\text{Br}$ | $35$ | $46$ ($81 - 35$) | $35$ | $81$ |
> | ${}_{29}^{65}\text{Cu}$ | $29$ | $36$ | $29$ | $65$ ($29 + 36$) |
>
> * **Row 1 ($\text{Iodine-131}$)**: Periodic table gives $\text{I}$ as $Z = 53$ ($53p$, $53e^-$). Neutrons $= 131 - 53 = 78$.
> * **Row 2 ($\text{Bromine-81}$)**: Periodic table gives $\text{Br}$ as $Z = 35$ ($35p$, $35e^-$). Neutrons $= 81 - 35 = 46$.
> * **Row 3 ($29p, 36n, 29e^-$)**: $Z = 29$ identifies **Copper ($\text{Cu}$)**. Mass number $A = 29 + 36 = 65$, giving ${}_{29}^{65}\text{Cu}$.

### 4️⃣ Classifying Metals, Nonmetals, & Metalloids

> [!example] 🧪 Problem 4 — Mapping Elements to Broad Categories
> **Question**: Classify the following three elements as a metal, nonmetal, or metalloid: silicon ($\text{Si}$), vanadium ($\text{V}$), bromine ($\text{Br}$).
>
> * A. nonmetal, metal, nonmetal, respectively
> * B. metal, metalloid, nonmetal, respectively
> * C. nonmetal, metal, metalloid, respectively
> * D. metalloid, metal, metalloid, respectively
> * E. None of these are correct

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> ==**Correct Answer: Option E — None of these are correct**== *(True order: metalloid, metal, nonmetal)*
>
> * **Silicon ($\text{Si}$)**: Sits directly on the diagonal staircase in Group `4A` $\rightarrow$ [[#🧱 2.5 Metals, Nonmetals, & Metalloids|Metalloid]].
> * **Vanadium ($\text{V}$)**: Sits in the central `B`-group transition block ($Z = 23$) $\rightarrow$ [[#🧱 2.5 Metals, Nonmetals, & Metalloids|Metal]].
> * **Bromine ($\text{Br}$)**: Sits in Group `7A` ([[#👨‍👩‍👧‍👦 Key Chemical Families|Halogens]]) on the upper right $\rightarrow$ [[#🧱 2.5 Metals, Nonmetals, & Metalloids|Nonmetal]].
> * Because none of the options A–D list `metalloid, metal, nonmetal` in that exact sequence, **Option E** is the deliberate trap answer.

### 5️⃣ Identifying Chemical Families

> [!example] 🧪 Problem 5 — Locating Elements by Group Name
> **Question**: Strontium ($\text{Sr}$) is a \_____, ruthenium ($\text{Ru}$) is a \_____, and iodine ($\text{I}$) is a \_____.
>
> * A. alkali metal, transition metal, halogen
> * B. transition metal, alkaline earth metal, halogen
> * C. alkaline earth metal, transition metal, halogen
> * D. transition metal, alkali metal, noble gas
> * E. alkali metal, actinide, halogen

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> ==**Correct Answer: Option C — alkaline earth metal, transition metal, halogen**==
>
> * **Strontium ($\text{Sr}$, $Z = 38$)**: Located in Column `2A` $\rightarrow$ [[#👨‍👩‍👧‍👦 Key Chemical Families|Alkaline earth metal]].
> * **Ruthenium ($\text{Ru}$, $Z = 44$)**: Located in the central `8B` block $\rightarrow$ [[#👨‍👩‍👧‍👦 Key Chemical Families|Transition metal]].
> * **Iodine ($\text{I}$, $Z = 53$)**: Located in Column `7A` $\rightarrow$ [[#👨‍👩‍👧‍👦 Key Chemical Families|Halogen]].

### 6️⃣ Distinguishing Physical Properties of Metals vs. Metalloids

> [!example] 🧪 Problem 6 — Property Exclusion Check
> **Question**: All of the following are characteristics of metals except:
>
> * A. Malleable
> * B. Ductile
> * C. Lustrous
> * D. Good conductors of heat
> * E. Act as semiconductors

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> ==**Correct Answer: Option E — Act as semiconductors**==
>
> * Metals are **full conductors** (electrons flow freely through metallic bonds), as well as shiny (**lustrous**), shapeable (**malleable**), and wire-drawable (**ductile**) — see [[#🧱 2.5 Metals, Nonmetals, & Metalloids|Three Broad Elemental Categories]].
> * Acting as a ==**semiconductor** is the signature trait of **metalloids**== (such as silicon and germanium), not true metals.

---
# 🧬 CHM015: General Chemistry — Lesson 3 Reviewer (Types of Substances)

---

## 🗂️ 3.1 Classification of Matter

### 🌳 Master Taxonomy of Matter

```mermaid
flowchart TD
    M[Matter] --> PS[Pure Substance<br/>Invariant Composition]
    M --> MX[Mixture<br/>Variable Composition]
    PS --> EL[Element<br/>Cannot be broken down chemically]
    PS --> CP[Compound<br/>2+ elements in fixed mass ratios]
    MX --> HO[Homogeneous / Solution<br/>Uniform throughout]
    MX --> HE[Heterogeneous<br/>Non-uniform; visible phases]
```

### 🔹 Pure Substances

* ⤷ **Pure Substance**: [[#^def-matter|Matter]] possessing an ==invariant (fixed) chemical composition== and distinct, reproducible physical and chemical properties. ^def-pure-substance
  * ↳ **Element**: A fundamental substance that ==cannot be separated into simpler substances by chemical methods== (see [[#^def-element|Element]]).
    > → *Examples*: Oxygen gas ($\text{O}_2$), Iron ($\text{Fe}$), Gold ($\text{Au}$).
  * ↳ **Compound**: A substance composed of ==two or more different [[#^def-element|elements]] chemically combined in fixed, whole-number mass proportions==; can be decomposed into simpler substances ==only by chemical methods==. ^def-compound
    > → *Example*: Water ($\text{H}_2\text{O}$) decomposes chemically into hydrogen ($\text{H}_2$) and oxygen ($\text{O}_2$) [[#^def-molecule|molecules]].

### 🔹 Mixtures

* ⤷ **Mixture**: [[#^def-matter|Matter]] consisting of two or more [[#^def-pure-substance|pure substances]] that ==retain their individual chemical identities==, vary in proportion, and can be separated by ==physical methods== (filtration, distillation, evaporation). ^def-mixture
  * ↳ **Homogeneous Mixture (Solution)**: A mixture possessing a ==uniform composition and identical properties throughout== at the molecular level. ^def-homogeneous
    > → *Examples*: Air ($\text{N}_2, \text{O}_2, \text{Ar}, \text{CO}_2$), aqueous sugar solution.
  * ↳ **Heterogeneous Mixture**: A mixture that is ==not uniform in composition or properties throughout==, displaying distinct visible phases or boundaries. ^def-heterogeneous
    > → *Examples*: Oil and water, soil, milk.

> [!warning] ⚠️ Exam Trap: Milk vs. Air
> * **Air** is a classic ==[[#^def-homogeneous|homogeneous mixture]]== (gases mix uniformly down to the molecular level).
> * **Milk** is classified in introductory chemistry as a ==[[#^def-heterogeneous|heterogeneous mixture]]== (a colloidal suspension of microscopic fat globules and proteins dispersed in water rather than a true molecular solution).

---

## ⚗️ 3.2 Compounds, Molecules, & Ions

### 📊 Molecular vs. Ionic Compounds

```mermaid
flowchart LR
    subgraph Molecular ["Molecular Compound (Covalent)"]
        NM1[Nonmetal] <-->|Electrons Shared| NM2[Nonmetal]
        NM2 --> U1[Discrete Neutral Molecules<br/>e.g., H₂O, CO₂]
    end
    subgraph Ionic ["Ionic Compound (Electrostatic)"]
        MT[Metal] -->|Electrons Transferred| NM3[Nonmetal]
        NM3 --> U2[3D Crystal Lattice of + and - Ions<br/>e.g., NaCl, CaF₂]
    end
```

| Dimension | Molecular Compounds | Ionic Compounds |
| :--- | :--- | :--- |
| **Constituent Elements** | Typically ==nonmetal + nonmetal== | Typically ==metal + nonmetal== |
| **Bonding Mechanism** | **Covalent bonds** (electrons are ==shared== between atoms) | **Ionic bonds** (electrons are ==transferred== from metal to nonmetal, creating electrostatic attraction between $+$ and $-$ ions) |
| **Smallest Structural Unit** | Discrete, electrically neutral ==molecules== | Continuous 3D ==crystal lattice== of alternating cations and anions |
| **Classic Examples** | Water ($\text{H}_2\text{O}$), Carbon monoxide ($\text{CO}$), Carbon dioxide ($\text{CO}_2$) | Sodium chloride ($\text{NaCl}$), Calcium fluoride ($\text{CaF}_2$), Magnesium bromide ($\text{MgBr}_2$) |

^def-molecular-ionic-compounds

### 🔹 Molecules & Ions

* ⤷ **Molecule**: The ==smallest uncharged individual unit of a [[#^def-compound|compound]]== formed by two or more [[#^def-atom|atoms]] covalently bonded together; dividing a molecule destroys its chemical identity. ^def-molecule
* ⤷ **Ion**: An [[#^def-atom|atom]] or covalently bonded group of atoms carrying a ==net electrical charge== due to losing or gaining electrons. ^def-ion
  * ↳ **Cation ($+$)**: A ==positively charged [[#^def-ion|ion]]== formed when a neutral atom ==loses== one or more electrons (typically metals with few valence electrons). ^def-cation
    > → *Examples*: $\text{Mg} \rightarrow \text{Mg}^{2+} + 2e^-$ and $\text{Al} \rightarrow \text{Al}^{3+} + 3e^-$.
  * ↳ **Anion ($-$)**: A ==negatively charged [[#^def-ion|ion]]== formed when a neutral atom ==gains== one or more electrons (typically nonmetals with nearly full valence shells). ^def-anion
    > → *Examples*: $\text{Cl} + e^- \rightarrow \text{Cl}^-$ and $\text{O} + 2e^- \rightarrow \text{O}^{2-}$.

---

## 📝 3.3 Chemical Formulas & Subscript Accounting

> [!abstract] ⚙️ Five Rules for Reading & Writing Chemical Formulas
> 1. **Element Symbols**: A chemical formula lists the symbols of every [[#^def-element|element]] present in the [[#^def-compound|compound]].
> 2. **Implied Subscript of 1**: When a formula contains ==only one atom of an element, the number `1` is omitted== (e.g., $\text{H}_2\text{SO}_4$ contains $1\text{ S}$ atom).
> 3. **Explicit Subscripts ($>1$)**: When more than one atom is present, a subscript immediately after the symbol states the exact atom count ($\text{H}_2\text{SO}_4$ has $2\ \text{H}$, $1\text{ S}$, and $4\ \text{O}$ atoms).
> 4. **Parentheses for Polyatomic Units**: When multiple copies of a multi-atom group occur, ==parentheses enclose the group and an outer subscript multiplies every atom inside==.
> 5. **Composition vs. Connectivity**: Formulas show the **number and kind** of atoms in a compound, ==not their spatial connectivity or bond geometry==.

^rules-chemical-formulas

> [!example] 🧪 Subscript Multiplier Drills
> * **Calcium Nitrate — $\text{Ca(NO}_3)_2$**:
>   * $\text{Ca}$: $1\text{ atom}$
>   * $\text{NO}_3^-$ group appears $2\text{ times}$ $\rightarrow$ $2 \times 1 = \mathbf{2\ \text{N atoms}}$ and $2 \times 3 = \mathbf{6\ \text{O atoms}}$.
> * **Potassium Phosphate — $\text{K}_3\text{PO}_4$**: $3\ \text{K}$ atoms, $1\ \text{P}$ atom, $4\ \text{O}$ atoms.
> * **Magnesium Hydroxide — $\text{Mg(OH)}_2$**: $1\ \text{Mg}$ atom, $2\ \text{O}$ atoms, $2\ \text{H}$ atoms.

---

## 🔋 3.4 Chemical Bonds & Noble Gas Stability

### 🔹 Chemical Bonding & The Octet Drive

* ⤷ **Chemical Bond**: The attractive force holding [[#^def-atom|atoms]] or [[#^def-ion|ions]] together in [[#^def-compound|compounds]]. During a chemical reaction, ==old bonds break and new bonds form==. ^def-chemical-bond
* ⤷ **Noble Gas Configuration Rule**: When representative (`s`- and `p`-block) [[#^def-element|elements]] form [[#^def-ion|ions]], they ==gain or lose electrons to achieve the exact electron configuration of the nearest Noble Gas== ($8$ valence electrons in the highest $n$ shell, or $2$ electrons for Helium). ^rule-noble-gas-config
  * ↳ **Thermodynamic Purpose**: Completing a full valence shell lowers the total potential energy of the atom, stabilising the resulting compound.

```mermaid
flowchart LR
    Na["Na (11e⁻)<br/>Group 1A Metal"] -->|Loses 1e⁻| NaIon["Na⁺ (10e⁻)<br/>Matches Neon (Ne)"]
    Cl["Cl (17e⁻)<br/>Group 7A Nonmetal"] -->|Gains 1e⁻| ClIon["Cl⁻ (18e⁻)<br/>Matches Argon (Ar)"]
```

> [!tip] 💡 Intuition: Why $\text{Na}^+$ and $\text{Cl}^-$ Stop at Charge $1$
> * **Sodium ($\text{Na}$, Group `1A`, $11e^-$)** sits one step past Neon ($10e^-$). Losing $1\text{ electron}$ gives $\text{Na}^+$ ($10e^-$), matching Neon's ultra-stable full shell. Losing a second electron would rip open that stable inner core—costing far too much energy.
> * **Chlorine ($\text{Cl}$, Group `7A`, $17e^-$)** sits one step short of Argon ($18e^-$). Gaining $1\text{ electron}$ gives $\text{Cl}^-$ ($18e^-$), completing its octet. Gaining a second electron would force it into a brand-new, high-energy outer shell.

---

### 📊 Predictable Main-Group Ion Charges

| Group | Family Name | Valence Electron Action | Predictable Ion Charge | Common Ions |
| :--- | :--- | :--- | :--- | :--- |
| **Group `1A`** | Alkali Metals | Lose $1e^-$ | ==$+1$== | $\text{Li}^+, \text{Na}^+, \text{K}^+, \text{Rb}^+$ |
| **Group `2A`** | Alkaline Earth Metals | Lose $2e^-$ | ==$+2$== | $\text{Mg}^{2+}, \text{Ca}^{2+}, \text{Sr}^{2+}, \text{Ba}^{2+}$ |
| **Group `3A`** | Boron Group (Metals) | Lose $3e^-$ | ==$+3$== | $\text{Al}^{3+}, \text{Ga}^{3+}$ |
| **Group `5A`** | Pnictogens (Nonmetals) | Gain $3e^-$ | ==$-3$== | $\text{N}^{3-}, \text{P}^{3-}$ |
| **Group `6A`** | Chalcogens (Nonmetals) | Gain $2e^-$ | ==$-2$== | $\text{O}^{2-}, \text{S}^{2-}, \text{Se}^{2-}$ |
| **Group `7A`** | Halogens | Gain $1e^-$ | ==$-1$== | $\text{F}^-, \text{Cl}^-, \text{Br}^-, \text{I}^-$ |

^ref-main-group-charges

> [!warning] ⚠️ Transition Metal Noble-Gas Trap
> Transition metals (`B` groups) rarely achieve a [[#^rule-noble-gas-config|noble-gas electron configuration]] when forming common [[#^def-cation|cations]] (e.g., $\text{Fe}^{3+}, \text{Ni}^{2+}, \text{Cr}^{3+}$ retain partially filled $d$-subshells). The classic exception is ==Titanium(IV) ($\text{Ti}^{4+}$)==: neutral $\text{Ti}$ ($Z = 22$) loses all $4$ outer electrons ($22 - 4 = 18e^-$), matching ==Argon ($\text{Ar}$, $Z = 18$)==.

---

## 🎯 Practice Problem Bank & Intuitive Walkthroughs

### 1️⃣ Classifying Everyday Matter (Learning Check)

> [!example] 🧪 Problem 1 — Classifying the 10 Substances
> **Question**: Classify each item as an **[[#^def-element|element]]**, **[[#^def-compound|compound]]**, **[[#^def-homogeneous|homogeneous mixture]]**, or **[[#^def-heterogeneous|heterogeneous mixture]]**:
> 1. Oxygen gas ($\text{O}_2$)
> 2. Milk
> 3. Sodium chloride ($\text{NaCl}$)
> 4. Air
> 5. Iron ($\text{Fe}$)
> 6. Oil and water
> 7. Carbon dioxide ($\text{CO}_2$)
> 8. Sugar solution
> 9. Soil
> 10. Gold ($\text{Au}$)

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> | # | Substance | Classification | Intuitive Reasoning |
> | :--- | :--- | :--- | :--- |
> | **1** | **Oxygen gas ($\text{O}_2$)** | ==Element== | Built from only one type of atom ($\text{O}$); cannot be decomposed chemically. |
> | **2** | **Milk** | ==Heterogeneous mixture== | Colloidal suspension of fat droplets and proteins in water; non-uniform across microscopic phases. |
> | **3** | **Sodium chloride ($\text{NaCl}$)** | ==Compound== | Two elements ($\text{Na}$ and $\text{Cl}$) chemically bonded in a fixed $1:1$ ratio. |
> | **4** | **Air** | ==Homogeneous mixture== | Uniform gaseous blend ($\text{N}_2, \text{O}_2, \text{Ar}, \text{CO}_2$) with identical properties throughout. |
> | **5** | **Iron ($\text{Fe}$)** | ==Element== | Fundamental pure metal consisting solely of iron atoms. |
> | **6** | **Oil and water** | ==Heterogeneous mixture== | Immiscible liquids that separate into two visibly distinct layers. |
> | **7** | **Carbon dioxide ($\text{CO}_2$)** | ==Compound== | Two nonmetals ($\text{C}$ and $\text{O}$) chemically bonded in a fixed $1:2$ atomic ratio. |
> | **8** | **Sugar solution** | ==Homogeneous mixture== | Sugar molecules disperse evenly in water to form a single uniform liquid phase. |
> | **9** | **Soil** | ==Heterogeneous mixture== | Visibly uneven blend of minerals, organic humus, moisture, and air pockets. |
> | **10** | **Gold ($\text{Au}$)** | ==Element== | Fundamental precious metal consisting solely of gold atoms. |

### 2️⃣ Identifying Covalent vs. Ionic Bonding

> [!example] 🧪 Problem 2 — Spotting the Covalent Molecule
> **Question**: Which species is most likely covalently bonded?
> * A. $\text{CsCl}$
> * B. $\text{NaF}$
> * C. $\text{CaF}_2$
> * D. $\text{CO}$
> * E. $\text{MgBr}_2$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option D — $\text{CO}$==**
>
> * **Rule of Thumb**: ==Metal + Nonmetal = Ionic== (electron transfer); ==Nonmetal + Nonmetal = Covalent== (electron sharing) — see [[#📊 Molecular vs. Ionic Compounds|Molecular vs. Ionic Compounds]].
> * $\text{CsCl}$, $\text{NaF}$, $\text{CaF}_2$, and $\text{MgBr}_2$ all pair a Group `1A` or `2A` **metal** with a Group `7A` **nonmetal** (all ionic).
> * **$\text{CO}$** pairs **Carbon** (nonmetal) with **Oxygen** (nonmetal), sharing electrons covalently.

### 3️⃣ Predicting Main-Group Ion Charges

> [!example] 🧪 Problem 3 — Determining Ion Charges Across Groups
> **Question**: What charges are aluminum, phosphorus, sulfur, strontium, and rubidium most likely to have when they become ions?
> * A. $-3, +3, +2, -2, -1$, respectively
> * B. $-5, -3, -2, +2, +1$, respectively
> * C. $+3, -3, -2, +2, +1$, respectively
> * D. $+13, +3, -2, +2, +2$, respectively
> * E. $+3, +5, -2, -2, +1$, respectively

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option C — $+3, -3, -2, +2, +1$, respectively==**
>
> * Count steps to the nearest noble gas (metals lose electrons; nonmetals gain electrons — see [[#📊 Predictable Main-Group Ion Charges|Predictable Main-Group Ion Charges]]):
>   1. **Aluminum ($\text{Al}$, Group `3A`)**: Metal $\rightarrow$ loses $3e^-$ $\rightarrow$ **$+3$**.
>   2. **Phosphorus ($\text{P}$, Group `5A`)**: Nonmetal ($3$ steps before Argon) $\rightarrow$ gains $3e^-$ $\rightarrow$ **$-3$**.
>   3. **Sulfur ($\text{S}$, Group `6A`)**: Nonmetal ($2$ steps before Argon) $\rightarrow$ gains $2e^-$ $\rightarrow$ **$-2$**.
>   4. **Strontium ($\text{Sr}$, Group `2A`)**: Alkaline earth metal $\rightarrow$ loses $2e^-$ $\rightarrow$ **$+2$**.
>   5. **Rubidium ($\text{Rb}$, Group `1A`)**: Alkali metal $\rightarrow$ loses $1e^-$ $\rightarrow$ **$+1$**.

### 4️⃣ Matching Ions to Noble Gas Configurations

> [!example] 🧪 Problem 4 — Isoelectronic Noble Gas Identification ($\text{Br}$ & $\text{S}$)
> **Question A**: Bromine tends to form a monatomic ion that has the electron configuration of a noble gas. What is the symbol of that noble gas?
> *(Choices: A. $\text{Ne}$ | B. $\text{Ar}$ | C. $\text{Kr}$ | D. $\text{Xe}$ | E. $\text{Rn}$)*
>
> **Question B**: Sulfur tends to form a monatomic ion that has the electron configuration of a noble gas. What is the symbol of the noble gas?
> *(Choices: A. $\text{Ne}$ | B. $\text{Ar}$ | C. $\text{Kr}$ | D. $\text{Xe}$ | E. $\text{Rn}$)*

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answers: ==Question A = Option C ($\text{Kr}$)== | ==Question B = Option B ($\text{Ar}$)==**
>
> * **Bromine ($\text{Br}$, $Z = 35$)**: Sits $1$ column left of **Krypton ($\text{Kr}$, $Z = 36$)** in Period 4. Gaining $1e^-$ forms $\text{Br}^-$ ($36e^-$), matching **$\text{Kr}$** ([[#^rule-noble-gas-config|Noble Gas Configuration Rule]]).
> * **Sulfur ($\text{S}$, $Z = 16$)**: Sits $2$ columns left of **Argon ($\text{Ar}$, $Z = 18$)** in Period 3. Gaining $2e^-$ forms $\text{S}^{2-}$ ($18e^-$), matching **$\text{Ar}$**.

### 5️⃣ Noble Gas Configuration in Transition & Post-Transition Ions

> [!example] 🧪 Problem 5 — Auditing Electron Counts of Multi-Valent Cations
> **Question**: Which ion has a noble gas electron configuration?
> * A. $\text{Fe}^{3+}$
> * B. $\text{Sn}^{2+}$
> * C. $\text{Ni}^{2+}$
> * D. $\text{Ti}^{4+}$
> * E. $\text{Cr}^{3+}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answer: ==Option D — $\text{Ti}^{4+}$==**
>
> * Noble gas electron counts are ==$2\ (\text{He}),\ 10\ (\text{Ne}),\ 18\ (\text{Ar}),\ 36\ (\text{Kr}),\ 54\ (\text{Xe}),\ 86\ (\text{Rn})$==. Subtract the positive charge from each element's [[#^def-atomic-number|atomic number ($Z$)]]:
>   * **A. $\text{Fe}^{3+}$**: $26 - 3 = 23e^-$ *(Not a noble gas)*
>   * **B. $\text{Sn}^{2+}$**: $50 - 2 = 48e^-$ *(Not a noble gas)*
>   * **C. $\text{Ni}^{2+}$**: $28 - 2 = 26e^-$ *(Not a noble gas)*
>   * **D. $\text{Ti}^{4+}$**: $22 - 4 = \mathbf{18e^-}$ $\rightarrow$ Matches **Argon ($\text{Ar}$, $Z = 18$)**.
>   * **E. $\text{Cr}^{3+}$**: $24 - 3 = 21e^-$ *(Not a noble gas)*

---
# 🏷️ CHM015: General Chemistry — Lesson 4 Reviewer (Chemical Nomenclature)

## 🧪 4.1 Depicting Molecules & Counting Atoms

### 🎨 Three Ways to Visualise Molecules

| Representation | What It Shows | Best Use Case | Classic Examples | 
| ----- | ----- | ----- | ----- | 
| **Structural Formula** | Elemental symbols connected by lines showing ==bond order and atom attachment== | Mapping which atoms are physically bonded together on paper | $\text{H-O-H}$ ($\text{H}_2\text{O}$), $\text{CH}_4$ | 
| **Ball-and-Stick Model** | Colour-coded spheres joined by rods showing ==3D bond angles and geometry== | Visualising spatial arrangement and bond angles in three dimensions | Methane ($\text{CH}_4$), Chloroform ($\text{CHCl}_3$) | 
| **Space-Filling Model** | Fused, overlapping spheres scaled to ==relative atomic radii== without sticks | Seeing actual molecular volume and outer electron-cloud contact | $\text{H}_2, \text{O}_2, \text{N}_2, \text{Cl}_2$, $\text{H}_2\text{O}$ | 

^def-molecular-representations

> [!info] 📖 Standard Sphere Colour Key
>
> * **Carbon (`C`)**: Black/Dark Grey | **Hydrogen (`H`)**: White | **Nitrogen (`N`)**: Blue | **Oxygen (`O`)**: Red
>
> * **Phosphorus (`P`)**: Orange | **Sulfur (`S`)**: Yellow | **Fluorine (`F`)**: Yellow-Green | **Chlorine (`Cl`)**: Green | **Bromine (`Br`)**: Dark Red | **Iodine (`I`)**: Purple

### 🔢 Rules for Counting Atoms in Complex Formulas

1. **Standard Subscripts**: A subscript immediately following an element symbol specifies the exact count of that atom. ==No subscript implies a count of `1`== (see [[#^rules-chemical-formulas|Chemical Formula Rules]]).

2. **Parentheses Multiplier**: Everything enclosed inside parentheses `( ... )` is multiplied by the subscript immediately outside the closing parenthesis.

3. **Hydrate Raised Dot ($\cdot$)**: A central dot followed by a coefficient and $\text{H}_2\text{O}$ (e.g., $\cdot 6\text{H}_2\text{O}$) indicates water [[#^def-molecule|molecules]] trapped in a crystal lattice. ==Multiply both $\text{H}_2$ and $\text{O}$ by the leading coefficient==.

^rules-atom-counting

> [!example] 🧪 Atom-Counting Walkthroughs
>
> * **Tert-butanol —** $(\text{CH}_3)_3\text{COH}$:
>
>   * Inside $(\text{CH}_3)_3$: $3 \times 1\text{ C} = 3\text{ C}$ and $3 \times 3\text{ H} = 9\text{ H}$.
>
>   * Outside parentheses ($\text{COH}$): $+1\text{ C}$, $+1\text{ O}$, $+1\text{ H}$.
>
>   * **Totals**: $4\text{ C}$, $10\text{ H}$, $1\text{ O} = \mathbf{15\text{ atoms total}}$.
>
> * **Cobalt(II) chloride hexahydrate —** $\text{CoCl}_2 \cdot 6\text{H}_2\text{O}$:
>
>   * Anhydrous salt ($\text{CoCl}_2$): $1\text{ Co}$, $2\text{ Cl}$.
>
>   * Water units ($6\text{H}_2\text{O}$): $6 \times 2 = 12\text{ H}$ and $6 \times 1 = 6\text{ O}$.
>
>   * **Totals**: $1\text{ Co}$, $2\text{ Cl}$, $12\text{ H}$, $6\text{ O} = \mathbf{21\text{ atoms total}}$.

## 🏛️ 4.2 Systematic Nomenclature & Ion Foundations

### 📛 Common vs. Systematic Names

* ⤷ **Chemical Nomenclature**: The ==systematic, rule-based naming== of chemical [[#^def-compound|compounds]] so every formula maps to one unambiguous name. ^def-chemical-nomenclature

* ⤷ **Common Names**: Arbitrary historical nicknames (e.g., *water*, *ammonia*, *laughing gas*) that ==reveal nothing about chemical composition== or properties. ^def-common-names

  > → *Example*: $\text{N}_2\text{O}$ has the common name **nitrous oxide** (*laughing gas*), whereas its systematic name is **dinitrogen monoxide**.

### ⚡ Monatomic Cations & Anions

* ⤷ **Monatomic Cations ($+$)**: Formed when neutral metals lose electrons; named ==identically to their parent element== followed by the word *ion* (see [[#^def-cation|Cation]]). ^def-monatomic-cation

  > → *Examples*: $\text{K}^+$ (**potassium ion**), $\text{Mg}^{2+}$ (**magnesium ion**), $\text{Al}^{3+}$ (**aluminum ion**).

* ⤷ **Monatomic Anions ($-$)**: Formed when neutral nonmetals gain electrons; named by taking the ==parent element stem + `-ide` suffix== (see [[#^def-anion|Anion]]). ^def-monatomic-anion

| Element | Stem | Anion Formula | Anion Name | Element | Stem | Anion Formula | Anion Name | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **Fluorine** | `fluor-` | $\text{F}^-$ | **Fluoride** | **Oxygen** | `ox-` | $\text{O}^{2-}$ | **Oxide** | 
| **Chlorine** | `chlor-` | $\text{Cl}^-$ | **Chloride** | **Sulfur** | `sulf-` | $\text{S}^{2-}$ | **Sulfide** | 
| **Bromine** | `brom-` | $\text{Br}^-$ | **Bromide** | **Nitrogen** | `nitr-` | $\text{N}^{3-}$ | **Nitride** | 
| **Iodine** | `iod-` | $\text{I}^-$ | **Iodide** | **Hydrogen** | `hydr-` | $\text{H}^-$ | **Hydride** | 

^ref-monatomic-anions

## 🧲 4.3 Ionic Compound Formulas & Naming

### ⚖️ Four Rules for Writing Ionic Formulas

1. **Cation First**: Always write the positively charged metal/[[#^def-cation|cation]] before the negatively charged [[#^def-anion|anion]].

2. **Net Electrical Neutrality**: Subscripts must balance total positive and negative charges to equal **zero**.

3. **Lowest Whole-Number Ratio**: Always ==reduce subscripts to the smallest whole numbers== (e.g., $\text{Mg}^{2+}$ and $\text{O}^{2-}$ form $\text{MgO}$, never $\text{Mg}_2\text{O}_2$).

4. **No Final Charges**: Omit individual [[#^def-ion|ion]] charges from the finished formula unit.

^rules-ionic-formulas

> [!tip] 💡 Intuition: The Criss-Cross Method (With Reduction Check)
> Swap the numerical magnitude of each ion's charge into the opposite ion's subscript, then simplify if both numbers share a common factor:
>
> $$
> \text{Al}^{3+} + \text{O}^{2-} \longrightarrow \text{Al}_2\text{O}_3 \qquad \text{vs.} \qquad \text{Ca}^{2+} + \text{S}^{2-} \longrightarrow \text{Ca}_2\text{S}_2 \xrightarrow{\div 2} \mathbf{\text{CaS}}
> $$

^method-criss-cross

### 🔀 Two Classes of Binary Ionic Compounds

```mermaid
flowchart TD
    Start["Binary Compound"] --> Check{"Metal + Nonmetal?"}
    Check -->|"No: Nonmetal + Nonmetal"| Mol["Binary Molecular<br/>Use Greek Prefixes<br/>e.g., CO₂ = carbon dioxide"]
    Check -->|"Yes: Ionic"| MetalType{"Fixed or Variable<br/>Metal Charge?"}
    MetalType -->|"Fixed: 1A, 2A, Al³⁺"| TypeI["Type I Ionic<br/>NO Roman Numerals<br/>e.g., Al₂O₃ = aluminum oxide"]
    MetalType -->|"Variable: Transition / Post-Transition"| TypeII["Type II Ionic<br/>Use Roman Numerals / Stock<br/>e.g., FeS = iron(II) sulfide"]
```

#### 🔹 Type I: Metals with a Fixed Single Charge (Main-Group `1A`, `2A`, $\text{Al}^{3+}$, etc.)

* ⤷ **Naming Rule**: `[Cation Name]` + `[Anion Stem + -ide]`. ==Never use Roman numerals or Greek prefixes== (`mono-`, `di-`, `tri-`). ^rule-type-i-naming

  > → *Examples*: $\text{MgBr}_2$ = **magnesium bromide** | $\text{Al}_2\text{O}_3$ = **aluminum oxide** (NOT *aluminum(III) oxide* and NOT *dialuminum trioxide*).

#### 🔹 Type II: Transition & Post-Transition Metals with Variable Charges

* ⤷ **Stock System (Modern)**: `[Cation Name]` + `([Roman Numeral Charge])` + `[Anion Stem + -ide]`. Deduce the metal's charge backward from the known [[#^def-monatomic-anion|anion]] charge. ^rule-stock-system

  > → *Example*: In $\text{FeS}$, sulfide is $\text{S}^{2-}$, forcing iron to be $\text{Fe}^{2+}$ $\rightarrow$ **iron(II) sulfide**.

* ⤷ **Classical System (Latin Roots)**: Uses ==`-ous` for the lower charge== and ==`-ic` for the higher charge== when a metal forms two common [[#^def-cation|cations]]. ^rule-classical-system

| Ion | Stock Name | Classical Name | Ion | Stock Name | Classical Name | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| $\text{Cu}^+$ | **Copper(I)** | **Cuprous** | $\text{Sn}^{2+}$ | **Tin(II)** | **Stannous** | 
| $\text{Cu}^{2+}$ | **Copper(II)** | **Cupric** | $\text{Sn}^{4+}$ | **Tin(IV)** | **Stannic** | 
| $\text{Fe}^{2+}$ | **Iron(II)** | **Ferrous** | $\text{Pb}^{2+}$ | **Lead(II)** | **Plumbous** | 
| $\text{Fe}^{3+}$ | **Iron(III)** | **Ferric** | $\text{Pb}^{4+}$ | **Lead(IV)** | **Plumbic** | 

^ref-type-ii-metals

## 🔗 4.4 Binary Molecular Compounds (Nonmetal + Nonmetal)

### 🏷️ Greek Prefix Nomenclature

* ⤷ **Naming Formula**: `[Prefix + First Nonmetal]` + `[Prefix + Second Nonmetal Stem + -ide]`. ^rule-binary-molecular-naming

* ⤷ **Two Critical Prefix Rules**: ^rule-greek-prefixes

  * ↳ **First Element**: ==Never use `mono-`== on the first element (e.g., $\text{CO}$ is **carbon monoxide**, never *monocarbon monoxide*).

  * ↳ **Vowel Elision**: ==Drop the trailing `-o` or `-a`== on prefixes like `mono-`, `tetra-`, `penta-`, or `deca-` before **oxide** to prevent awkward double vowels (e.g., $\text{P}_4\text{O}_{10}$ is **tetraphosphorus decoxide**, and $\text{N}_2\text{O}_5$ is **dinitrogen pentoxide**).

| Count | Prefix | Count | Prefix | 
| ----- | ----- | ----- | ----- | 
| **1** | `mono-` *(2nd element only)* | **6** | `hexa-` | 
| **2** | `di-` | **7** | `hepta-` | 
| **3** | `tri-` | **8** | `octa-` | 
| **4** | `tetra-` | **9** | `nona-` | 
| **5** | `penta-` | **10** | `deca-` | 

^ref-greek-prefixes

## 🧩 4.5 Polyatomic Ions & Oxyanions

### 📋 Master Reference Table of Common Polyatomic Ions

| Charge | Ion Name | Formula | Ion Name | Formula | 
| ----- | ----- | ----- | ----- | ----- | 
| **$+1$** | **Ammonium** | $\text{NH}_4^+$ | — | — | 
| **$-1$** | **Acetate** | $\text{C}_2\text{H}_3\text{O}_2^-$ | **Hydroxide** | $\text{OH}^-$ | 
| **$-1$** | **Cyanide** | $\text{CN}^-$ | **Nitrate** | $\text{NO}_3^-$ | 
| **$-1$** | **Hydrogen carbonate** *(Bicarbonate)* | $\text{HCO}_3^-$ | **Nitrite** | $\text{NO}_2^-$ | 
| **$-1$** | **Hydrogen sulfate** *(Bisulfate)* | $\text{HSO}_4^-$ | **Permanganate** | $\text{MnO}_4^-$ | 
| **$-1$** | **Bromate** | $\text{BrO}_3^-$ | **Chlorate** | $\text{ClO}_3^-$ | 
| **$-2$** | **Carbonate** | $\text{CO}_3^{2-}$ | **Sulfate** | $\text{SO}_4^{2-}$ | 
| **$-2$** | **Chromate** | $\text{CrO}_4^{2-}$ | **Sulfite** | $\text{SO}_3^{2-}$ | 
| **$-2$** | **Dichromate** | $\text{Cr}_2\text{O}_7^{2-}$ | — | — | 
| **$-3$** | **Phosphate** | $\text{PO}_4^{3-}$ | — | — | 

^ref-polyatomic-ions

### 🪜 Oxyanion Prefix & Suffix Ladder

* ⤷ **Oxyanions**: [[#📋 Master Reference Table of Common Polyatomic Ions|Polyatomic anions]] containing oxygen bonded to a central nonmetal. ^def-oxyanions

* ⤷ **Relative Oxygen Ladder** (all members share the ==exact same ionic charge==): ^ladder-oxyanions

  * `per-[root]-ate` $\rightarrow$ **$+1\text{ O}$** more than `-ate` (e.g., $\text{ClO}_4^-$ = **perchlorate**)

  * `[root]-ate` $\rightarrow$ **Base reference** ion (e.g., $\text{ClO}_3^-$ = **chlorate**)

  * `[root]-ite` $\rightarrow$ **$-1\text{ O}$** fewer than `-ate` (e.g., $\text{ClO}_2^-$ = **chlorite**)

  * `hypo-[root]-ite` $\rightarrow$ **$-1\text{ O}$** fewer than `-ite` (e.g., $\text{ClO}^-$ = **hypochlorite**)

```mermaid
flowchart BT
    Hypo["hypo-[root]-ite (-2 O)<br/>ClO⁻ = hypochlorite"] -->|"+1 O"| Ite["[root]-ite (-1 O)<br/>ClO₂⁻ = chlorite"]
    Ite -->|"+1 O"| Ate["[root]-ate (Base)<br/>ClO₃⁻ = chlorate"]
    Ate -->|"+1 O"| Per["per-[root]-ate (+1 O)<br/>ClO₄⁻ = perchlorate"]
```

### 🧬 Multi-Cation & Hydrogen-Containing Salts

* ⤷ **Naming Rule**: Name every [[#^def-cation|cation]] in sequence first, followed by the [[#^def-anion|anion]]. The prefix `bi-` is an accepted classical shorthand for `hydrogen` in $-1$ [[#^def-oxyanions|oxyanions]] (e.g., $\text{NaHCO}_3$ = **sodium hydrogen carbonate** or **sodium bicarbonate**). ^rule-multi-cation-salts

  > → *Examples*: $\text{NaHS}$ = **sodium hydrogen sulfide** | $\text{MgNH}_4\text{PO}_4$ = **magnesium ammonium phosphate** | $\text{NaKSO}_4$ = **sodium potassium sulfate**.

## 🧪 4.6 Naming Acids (Binary Acids & Oxy-Acids)

### 🧭 Acid Decision Flowchart

```mermaid
flowchart TD
    A["Acid Formula Begins with H"] --> B{"Contains Oxygen?"}
    B -->|"No: Binary Acid"| C["hydro + [root] + -ic acid<br/>e.g., HCl(aq) → hydrochloric acid"]
    B -->|"Yes: Oxy-Acid"| D{"Anion Suffix?"}
    D -->|"Ends in -ate"| E["[root] + -ic acid<br/>e.g., H₂SO₄ → sulfuric acid"]
    D -->|"Ends in -ite"| F["[root] + -ous acid<br/>e.g., HNO₂ → nitrous acid"]
```

### ⚠️ State-Dependent Naming Trap: Gas vs. Aqueous

* ⤷ **Pure Gas `(g)`**: Named as a standard [[#🔗 4.4 Binary Molecular Compounds (Nonmetal + Nonmetal)|binary molecular]]/ionic [[#^def-compound|compound]] (e.g., $\text{HCl(g)}$ = ==hydrogen chloride==). ^trap-acid-state

* ⤷ **Aqueous Solution `(aq)`**: Dissolved in water, it behaves as an acid and takes the acid name (e.g., $\text{HCl(aq)}$ = ==hydrochloric acid==).

> [!check] 🔢 Chlorine Oxyanion-to-Oxyacid Complete Ladder
>
> * $\text{ClO}^-$ (**hypochlorite**) $\longrightarrow$ $\text{HClO}$ (**hypochlorous acid**)
>
> * $\text{ClO}_2^-$ (**chlorite**) $\longrightarrow$ $\text{HClO}_2$ (**chlorous acid**)
>
> * $\text{ClO}_3^-$ (**chlorate**) $\longrightarrow$ $\text{HClO}_3$ (**chloric acid**)
>
> * $\text{ClO}_4^-$ (**perchlorate**) $\longrightarrow$ $\text{HClO}_4$ (**perchloric acid**)

## 🎯 Practice Problem Bank & Intuitive Walkthroughs

### 1️⃣ Counting Atoms in Hydrates & Parentheses

> [!example] 🧪 Problem 1 — Multi-Formula Atom Accounting
> **Question**: Count the number of each type of atom in:
> (a) $\text{Na}_2\text{CO}_3$ | (b) $(\text{NH}_4)_2\text{SO}_4$ | (c) $\text{Mg}_3(\text{PO}_4)_2$ | (d) $\text{CuSO}_4 \cdot 5\text{H}_2\text{O}$ | (e) $(\text{C}_2\text{H}_5)_2\text{N}_2\text{H}_2$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Atom Counts** (see [[#🔢 Rules for Counting Atoms in Complex Formulas|Atom-Counting Rules]]):
>
> * **(a)** $\text{Na}_2\text{CO}_3$: $2\text{ Na},\ 1\text{ C},\ 3\text{ O}$ (No parentheses; implied `1` on $\text{C}$).
>
> * **(b)** $(\text{NH}_4)_2\text{SO}_4$: Double the $\text{NH}_4$ unit ($2\text{ N}, 8\text{ H}$) + $1\text{ S},\ 4\text{ O}$.
>
> * **(c)** $\text{Mg}_3(\text{PO}_4)_2$: $3\text{ Mg}$ + double the $\text{PO}_4$ unit ($2\text{ P}, 8\text{ O}$).
>
> * **(d)** $\text{CuSO}_4 \cdot 5\text{H}_2\text{O}$: $1\text{ Cu},\ 1\text{ S}$, and $4\text{ O}$ from sulfate + $5\text{ O}$ from $5\text{H}_2\text{O} = \mathbf{9\text{ O}}$ total, plus $5 \times 2 = \mathbf{10\text{ H}}$.
>
> * **(e)** $(\text{C}_2\text{H}_5)_2\text{N}_2\text{H}_2$: Double $\text{C}_2\text{H}_5$ ($4\text{ C}, 10\text{ H}$) + $2\text{ N}$ + $2\text{ H}$ = $\mathbf{4\text{ C},\ 12\text{ H},\ 2\text{ N}}$ *(remember to combine both* $\text{H}$ *groups!)*.

### 2️⃣ Ionic Formula Criss-Cross & Reduction

> [!example] 🧪 Problem 2 — Writing Neutral Ionic Formulas
> **Question A**: Correct formula unit composed of potassium and oxygen ions? *(Choices:* $\text{KO}, \text{KO}_2, \text{K}_2\text{O}, \text{P}_2\text{O}_3, \text{K}_2\text{O}_2$*)*
> **Question B**: Correct formula unit composed of $\text{Fe}^{3+}$ and sulfide ions? *(Choices:* $\text{FeS}, \text{Fe}_3\text{S}_2, \text{FeS}_3, \text{Fe}_2\text{S}_3, \text{Fe}_4\text{S}_6$*)*
> **Question C**: Correct formula unit composed of ions of magnesium and nitrogen? *(Choices:* $\text{MgN}, \text{Mg}_3\text{N}_2, \text{Mn}_3\text{N}_2, \text{N}_3\text{Mg}_2, \text{Mn}_2\text{N}_3$*)*
> **Question D**: Chemical formula for calcium sulfide? *(Choices:* $\text{Ca}_2\text{S}, \text{CaS}, \text{CaS}_2, \text{Ca}_2\text{S}_3$*)*

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answers: A = ==$\text{K}_2\text{O}$== | B = ==$\text{Fe}_2\text{S}_3$== | C = ==$\text{Mg}_3\text{N}_2$== | D = ==$\text{CaS}$==**
>
> Using the [[#^method-criss-cross|Criss-Cross Method]] & [[#⚖️ Four Rules for Writing Ionic Formulas|Ionic Formula Rules]]:
>
> * **Potassium + Oxygen**: $\text{K}^+$ (Group `1A`) and $\text{O}^{2-}$ (Group `6A`) $\rightarrow$ criss-cross gives $\text{K}_2\text{O}$.
>
> * $\text{Fe}^{3+}$ **+ Sulfide ($\text{S}^{2-}$)**: Criss-cross gives $\text{Fe}_2\text{S}_3$ (never leave unreduced $\text{Fe}_4\text{S}_6$).
>
> * **Magnesium + Nitrogen**: $\text{Mg}^{2+}$ (Group `2A`) and $\text{N}^{3-}$ (Group `5A`) $\rightarrow$ $\text{Mg}_3\text{N}_2$ *(watch out for the* $\text{Mn}$ *manganese distractor!)*.
>
> * **Calcium Sulfide**: $\text{Ca}^{2+}$ and $\text{S}^{2-}$ balance $1:1$ $\rightarrow$ $\text{Ca}_2\text{S}_2$ reduces to $\text{CaS}$.

### 3️⃣ Type I vs. Type II Metal Nomenclature

> [!example] 🧪 Problem 3 — Knowing When to Use Roman Numerals
> **Question A**: Name $\text{Al}_2\text{O}_3$. *(Choices: Aluminum(III) oxide, Dialuminum trioxide, Aluminum oxide, Aluminum(III) trioxide)*
> **Question B**: Name $\text{CrCl}_3$. *(Choices: Chromium chloride, Chromium(II) chloride, Chromium(III) chloride, Chromium trichloride)*
> **Question C**: Formula for tin(IV) fluoride? *(Choices:* $\text{SnF}, \text{SnF}_2, \text{SnF}_3, \text{SnF}_4$*)*
> **Question D**: Name $\text{CuCl}_2$. *(Choices: Copper chloride, Copper(III) chloride, Copper(II) chloride, Cuprous chloride)*

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> **Correct Answers: A = ==Aluminum oxide== | B = ==Chromium(III) chloride== | C = ==$\text{SnF}_4$== | D = ==Copper(II) chloride==**
>
> * $\text{Al}_2\text{O}_3$: Aluminum is a fixed $+3$ main-group metal, so ==no Roman numeral and no Greek prefixes== are allowed ([[#^rule-type-i-naming|Type I Naming Rule]]) $\rightarrow$ **aluminum oxide**.
>
> * $\text{CrCl}_3$ **&** $\text{CuCl}_2$: Chromium and copper are transition metals with variable charges ([[#^rule-stock-system|Stock System]]). Because each $\text{Cl}^-$ is $-1$, three chlorides force $\text{Cr}^{3+}$ (**chromium(III) chloride**), and two chlorides force $\text{Cu}^{2+}$ (**copper(II) chloride** / *cupric chloride*, not *cuprous*).
>
> * **Tin(IV) fluoride**: Roman numeral `(IV)` explicitly tells you $\text{Sn}^{4+}$. Pairing with $\text{F}^-$ ($-1$) requires four fluorides $\rightarrow$ $\text{SnF}_4$.

### 4️⃣ Binary Molecular Prefixes (Nonmetal + Nonmetal)

> [!example] 🧪 Problem 4 — Prefix Selection & Vowel Elision
> **Question**: Convert each formula to its systematic name, or each systematic name to its chemical formula:
>
> 1. $\text{SO}_2$
>
> 2. $\text{N}_2\text{O}_5$
>
> 3. $\text{P}_4\text{O}_{10}$
>
> 4. $\text{C}_3\text{N}_2$
>
> 5. $\text{ICl}_3$
>
> 6. Nitrogen triiodide
>
> 7. Disulfur decafluoride

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
>
> * **1.** $\text{SO}_2$ $\rightarrow$ **Sulfur dioxide** *(omit `mono-` on the first element — see [[#^rule-greek-prefixes|Greek Prefix Rules]])*.
>
> * **2.** $\text{N}_2\text{O}_5$ $\rightarrow$ **Dinitrogen pentoxide** *(drop `a` in `penta-` before `oxide`)*.
>
> * **3.** $\text{P}_4\text{O}_{10}$ $\rightarrow$ **Tetraphosphorus decoxide** *(drop `a` in `deca-` before `oxide`)*.
>
> * **4.** $\text{C}_3\text{N}_2$ $\rightarrow$ **Tricarbon dinitride** *(both elements are nonmetals* $\rightarrow$ *use Greek prefixes)*.
>
> * **5.** $\text{ICl}_3$ $\rightarrow$ **Iodine trichloride** *(two nonmetals; omit `mono-` on iodine)*.
>
> * **6. Nitrogen triiodide** $\rightarrow$ **$\text{NI}_3$** *(1 N + 3 I; do not confuse `triiodide` with iodate* $\text{IO}_3^-$*)*.
>
> * **7. Disulfur decafluoride** $\rightarrow$ **$\text{S}_2\text{F}_{10}$** *(2 S + 10 F; never simplify molecular formulas to empirical* $\text{SF}_5$*!)*.

> [!warning] ⚠️ Critical Distinction: Ionic vs. Molecular Formulas
>
> * **Ionic formulas** are empirical ratios and ==must be reduced== ($\text{Ca}_2\text{S}_2 \rightarrow \text{CaS}$).
>
> * **Molecular formulas** represent exact atom counts inside a discrete molecule and ==must NEVER be reduced== ($\text{S}_2\text{F}_{10}$ stays $\text{S}_2\text{F}_{10}$, never $\text{SF}_5$).

### 5️⃣ Polyatomic & Multi-Cation Salts

> [!example] 🧪 Problem 5 — Decoding Polyatomic Ions
> **Question**: Write the systematic name for each of the following polyatomic and multi-cation compounds:
>
> 1. $\text{NaNO}_3$
>
> 2. $\text{KCN}$
>
> 3. $\text{LiClO}_2$
>
> 4. $\text{NH}_4\text{I}$
>
> 5. $\text{KAl(SO}_4)_2$
>
> 6. $\text{Ca(HSO}_3)_2$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
>
> * **1.** $\text{NaNO}_3$ $\rightarrow$ **Sodium nitrate** ($\text{Na}^+$ + $\text{NO}_3^-$ nitrate; $\text{NO}_2^-$ is nitrite — see [[#📋 Master Reference Table of Common Polyatomic Ions|Polyatomic Ions Table]]).
>
> * **2.** $\text{KCN}$ $\rightarrow$ **Potassium cyanide** ($\text{K}^+$ fixed charge + $\text{CN}^-$ cyanide; no Roman numerals or `mono-`).
>
> * **3.** $\text{LiClO}_2$ $\rightarrow$ **Lithium chlorite** ($\text{ClO}_3^-$ is chlorate $\rightarrow$ one less O is $\text{ClO}_2^-$ **chlorite** via [[#^ladder-oxyanions|Oxyanion Ladder]]).
>
> * **4.** $\text{NH}_4\text{I}$ $\rightarrow$ **Ammonium iodide** ($\text{NH}_4^+$ is the **ammonium** cation; $\text{NH}_3$ is neutral ammonia).
>
> * **5.** $\text{KAl(SO}_4)_2$ $\rightarrow$ **Potassium aluminum sulfate** (two fixed-charge cations $\text{K}^+$ and $\text{Al}^{3+}$ + sulfate $\text{SO}_4^{2-}$; no `di-` prefix or Roman numerals).
>
> * **6.** $\text{Ca(HSO}_3)_2$ $\rightarrow$ **Calcium hydrogen sulfite** ($\text{Ca}^{2+}$ + two $\text{HSO}_3^-$ **hydrogen sulfite** / bisulfite ions).

### 6️⃣ Naming Binary Acids & Oxy-Acids

> [!example] 🧪 Problem 6 — Applying the Acid Suffix Rules
> **Question**: Name each of the following acids:
>
> 1. $\text{H}_2\text{SO}_4$
>
> 2. $\text{HNO}_2$
>
> 3. $\text{HCl(aq)}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
>
> * **1.** $\text{H}_2\text{SO}_4$ $\rightarrow$ **Sulfuric acid** (contains oxygen $\rightarrow$ derived from **sulfate** $\text{SO}_4^{2-}$ $\rightarrow$ `-ate` becomes `-ic acid` via [[#🧭 Acid Decision Flowchart|Acid Decision Flowchart]]).
>
> * **2.** $\text{HNO}_2$ $\rightarrow$ **Nitrous acid** (contains oxygen $\rightarrow$ derived from **nitrite** $\text{NO}_2^-$ $\rightarrow$ `-ite` becomes `-ous acid`).
>
> * **3.** $\text{HCl(aq)}$ $\rightarrow$ **Hydrochloric acid** (no oxygen + `(aq)` state $\rightarrow$ `hydro-` + `chlor-` + `-ic acid` — see [[#⚠️ State-Dependent Naming Trap: Gas vs. Aqueous|Gas vs. Aqueous Trap]]).