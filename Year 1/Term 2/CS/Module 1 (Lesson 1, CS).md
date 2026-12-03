# 🏛️ Discrete Structures [CO1] — Lesson 1: Logic and Proofs

---

## 🧱 1. Propositional Logic & Atomic Statements

> [!info] 📖 Lexicon & First Principles
> - **Declarative Sentence**: A statement that asserts a fact or claim (e.g., *"The sky is blue"*), as opposed to a question, command, or exclamation.
> - **Truth Value**: The binary classification of a statement as strictly **True ($T$)** or **False ($F$)**.
> - **Open Variable**: An unspecified placeholder (like $x$ in $x + 1 = 5$) whose missing value prevents a sentence from being definitively true or false.

### 🔹 Core Fundamentals
- ⤷ **Proposition**: A declarative sentence that is ==strictly either True ($T$) or False ($F$)==, and never both or neither.
  - ↳ **Atomic Variables**: Uppercase letters ($P, Q, R$) representing basic, indivisible propositions that cannot be broken down into smaller logical claims.
  - ↳ **Well-Formed Formula (WFF)**: A grammatically valid compound logical expression constructed by combining atomic variables with logical connectives and proper parentheses.
  - ↳ **Law of Excluded Middle**: The foundational axiom stating that ==no statement can be both true and false simultaneously== (nor can it sit in a grey area in between).
  > → *True Proposition ($T$)*: "$2 + 2 = 4$"
  > → *False Proposition ($F$)*: "All integers are even."
  > ❌ *Not a Proposition*: "$x + 1 = 5$" (contains an unbound open variable $x$).

### 🔹 What Disqualifies a Sentence? (The 4 Non-Propositions)
1. **Imperatives (Commands)**: Instructions such as *"Solve $3x - 7 = 14$"* are actions to perform, not truth claims.
2. **Interrogatives (Questions)**: *"Is $7$ a prime number?"* requests information rather than asserting it.
3. **Open Sentences**: Statements with unquantified variables (e.g., $x + 1 = 5$) fluctuate between true and false depending on $x$. *(Note: Binding $x$ with a quantifier such as "for all real $x$" locks in a fixed truth value and turns it into a valid proposition.)*
4. **Self-Referential Paradoxes**: Sentences such as *"This sentence is false"* trigger an infinite logical loop—if true, it must be false; if false, it must be true—directly violating the Law of Excluded Middle.

> [!tip] 💡 Intuition & Mental Model — The Courtroom Gavel Test
> Imagine a judge listening to the sentence in a courtroom. If the judge can immediately bang a gavel and rule **"True"** or **"False"** without asking *"Who is $x$?"* or *"Are you giving me an order?"*, you have a valid proposition.

---

## 🔗 2. The Five Logical Connectives & Truth Tables

- ⤷ **Truth Table Size Rule**: For $n$ distinct propositional variables, a complete truth table always contains ==exactly $2^n$ rows==.
  - ↳ *Why $2^n$?*: Each variable has $2$ possible states ($T$ or $F$). By the multiplication principle, $n$ independent variables yield $2 \times 2 \times \dots \times 2 = 2^n$ unique combinations.

### 🔹 Master Connectives Reference

| Connective | Symbol | Formal Name | Exact Truth Rule |
| :--- | :---: | :--- | :--- |
| **NOT** | $\neg P$ | Negation | Inverts the truth value of $P$ ($T \leftrightarrow F$). |
| **AND** | $P \wedge Q$ | Conjunction | True ==only when both== $P$ and $Q$ are True. |
| **OR** | $P \vee Q$ | Disjunction | True when ==at least one== operand is True (inclusive OR). |
| **IF–THEN** | $P \rightarrow Q$ | Conditional | False ==only when== antecedent $P$ is True and consequent $Q$ is False. |
| **IFF** | $P \leftrightarrow Q$ | Biconditional | True when $P$ and $Q$ share ==identical truth values== ($T,T$ or $F,F$). |

---

### 🔹 Conditional Statements ($P \rightarrow Q$)

> [!bug] 🚨 Lecture Material Discrepancy
> In the lecture truth table for $P \rightarrow Q$, Row 2 contains a typographical transposition printing `F T | F` instead of `T F | F`. Always follow the formal rule stated beneath the table: $P \rightarrow Q$ is False **only** when $P$ is True and $Q$ is False.

- ⤷ **Anatomy**: $P$ is the **Antecedent** (hypothesis/condition); $Q$ is the **Consequent** (conclusion/result).
  - ↳ **Vacuously True**: Occurs when the ==antecedent $P$ is False==. Because the condition was never met, the implication cannot be violated.
    > → *Example*: "If $1 = 2$, then $39 = 12$." ($F \rightarrow F \equiv T$)
  - ↳ **Trivially True**: Occurs when the ==consequent $Q$ is True==. Regardless of $P$, the conclusion already holds.
    > → *Example*: "If $1 = 2$, then $2 + 2 = 4$." ($F \rightarrow T \equiv T$)
  - ↳ **Material Equivalence**: Every conditional can be rewritten without "If–Then" using negation and disjunction:
    $$P \rightarrow Q \equiv \neg P \vee Q$$

> [!tip] 💡 Intuition & Mental Model — The Broken Promise Rule
> Treat $P \rightarrow Q$ as a promise: *"If you pass the exam ($P$), I will buy you dinner ($Q$)."*
> - You are **only a liar (False)** when your friend passes ($T$) and you refuse to buy dinner ($F$).
> - If they fail ($F$), your promise was never put to the test—whether you buy them dinner out of kindness ($T$) or not ($F$), you never broke your word, so you remain innocent (**True**).

#### 🔄 The Four Conditional Transformations (for $A \rightarrow B$)
- ⤷ **Original ($A \rightarrow B$)**: "$A$ is a sufficient condition for $B$"; "$B$ is a necessary condition for $A$."
- ⤷ **Converse ($B \rightarrow A$)**: Swaps $A$ and $B$. ==NOT logically equivalent== to the original.
- ⤷ **Inverse ($\neg A \rightarrow \neg B$)**: Negates both $A$ and $B$. ==NOT equivalent== to the original (it is equivalent to the converse).
- ⤷ **Contrapositive ($\neg B \rightarrow \neg A$)**: Swaps AND negates both. ==ALWAYS logically equivalent== to the original.

---

### 🔹 Biconditional Statements ($P \leftrightarrow Q$)
- ⤷ **Definition**: Read as *"$P$ if and only if $Q$"* ($P \text{ iff } Q$). It asserts that $P$ and $Q$ are logically locked together—both true or both false.
  - ↳ **Conjunction of Conditionals**: Formally equivalent to a two-way street:
    $$(P \leftrightarrow Q) \equiv (P \rightarrow Q) \wedge (Q \rightarrow P)$$
  - ↳ **Proof Requirement**: Proving an `iff` statement strictly requires proving ==both the forward ($P \rightarrow Q$) and reverse ($Q \rightarrow P$) directions==.
  > → *Example*: "$x$ is odd iff $8 \mid (x^2 - 1)$." (Test $x = 3$: $3$ is odd and $8 \mid 8$ is True.)

---

### 🔹 Operator Precedence & Semantic Classifications
- ⤷ **Order of Operations (Highest to Lowest)**:
  $$\neg \quad , \quad \wedge \quad , \quad \vee \quad , \quad \rightarrow \quad , \quad \leftrightarrow$$

> [!tip] 💡 Recall Hack — Precedence Mnemonic
> **N**ever **A**rgue **O**ver **I**mplied **B**iconditionals ($\neg ,  \wedge ,  \vee ,  \rightarrow ,  \leftrightarrow$).

- ⤷ **Truth Table Semantic Classifications**:
  - ↳ **Tautology**: Final column is ==100% True== across every single row.
  - ↳ **Contradiction**: Final column is ==100% False== across every single row.
  - ↳ **Contingency**: Final column contains a ==mix of True and False== rows (e.g., $\neg P \rightarrow Q \wedge R$ evaluates to 5 True rows and 3 False rows).

> [!check] 🔢 High-Yield Logical Equivalences (Must-Memorise)
> - **De Morgan's Laws**: $\neg(A \wedge B) \equiv \neg A \vee \neg B$ and $\neg(A \vee B) \equiv \neg A \wedge \neg B$
> - **Distributive Laws**: $A \wedge (B \vee C) \equiv (A \wedge B) \vee (A \wedge C)$ and $A \vee (B \wedge C) \equiv (A \vee B) \wedge (A \vee C)$
> - **Negation of a Conditional**: $\neg(A \rightarrow B) \equiv A \wedge \neg B$ *(negating an If–Then yields an AND statement, never another If–Then!)*
> - **Quantifier Negation**: $\neg(\text{Every } x \text{ is } P) \equiv \text{Some } x \text{ is not } P$; $\neg(\text{Some } x \text{ is } P) \equiv \text{Every } x \text{ is not } P$

---

## 🔌 3. Boolean Algebra & Digital Logic Gates

- ⤷ **Physical Voltage Mapping**: Digital circuits execute Boolean algebra physically using ==High Voltage ($1 = \text{True}$)== and ==Low Voltage ($0 = \text{False}$)==.
- ⤷ **The Three Basic Logic Gates**:
  - ↳ **AND Gate ($x \cdot y$)**: Outputs $1$ only when both inputs are $1$.
  - ↳ **OR Gate ($x + y$)**: Outputs $1$ if at least one input is $1$.
  - ↳ **NOT Gate ($\overline{x}$)**: Inverts a single binary signal ($0 \leftrightarrow 1$).
- ⤷ **Functional Completeness**: Either the set $\{\text{AND, OR, NOT}\}$ or the ==single gate $\{\text{NAND}\}$ alone== is sufficient to construct any possible digital logic circuit.
- ⤷ **Circuit Simplification**: Applying Boolean algebra identities ==minimises hardware gate count, physical cost, and signal propagation delay==.

> [!tip] 💡 Intuition & Recall Hack — Spotting Gate Shapes
> - **AND** ends with the letter **D** $\rightarrow$ the gate has a flat back and a rounded **D**-shape.
> - **OR** curves inward at the back like a rocket nosecone.
> - **NOT** is a triangle with a tiny **inverter bubble** at its tip (the bubble is what performs the flip).

### 🔹 Worked Hardware Example: Simplified Half-Adder
- ⤷ **Purpose**: Adds two single binary digits $x$ and $y$ to produce a `summand` (sum) bit and a `carry` bit, optimised to use ==4 gates instead of 6==.
  - ↳ $\text{carry}(x, y) = x \cdot y$
  - ↳ $\text{summand}(x, y) = (x + y) \cdot \overline{(x \cdot y)}$

> [!bug] 🚨 Lecture Material Discrepancy
> In the Half-Adder truth table on the lecture slide, rows 2 and 3 both mistakenly print `0 0 1 | 1`. The mathematically correct 4-row table is shown below:

![[Pasted image 20261203144727.png|602]]

| $x$ | $y$ | $\text{carry}$ ($x \cdot y$) | $\text{summand}$ |
| :-: | :-: | :-: | :-: |
| $0$ | $0$ | $0$ | $0$ |
| $0$ | $1$ | $0$ | $1$ |
| $1$ | $0$ | $0$ | $1$ |
| $1$ | $1$ | $1$ | $0$ |

> [!check] 🔢 Boolean Simplification Toolkit & Full DNF
> - **Absorption Laws (#1 Simplification Weapon)**: $x + (x \cdot y) = x$ and $x \cdot (x + y) = x$
> - **Identity & Domination**: $x + 0 = x$, $x \cdot 1 = x$, $x + 1 = 1$, $x \cdot 0 = 0$
> - **Idempotent & Complement**: $x + x = x$, $x \cdot x = x$, $x + \overline{x} = 1$, $x \cdot \overline{x} = 0$
> - **3-Second Full DNF Recipe**: Circle every $T$ (or $1$) row in the output column. For each circled row, write an AND bundle (**minterm**) of all variables (plain if $T$, negated if $F$), then join all bundles with $\vee$.

---

## ✍️ 4. Worked Solutions: Boardworks 1 to 12

### 🧭 Boardwork 1: Classify Each Statement
- **Item A**: *"Every prime greater than $2$ is odd."* $\rightarrow$ **True Proposition** ($2$ is the sole even prime).
- **Item B**: *"Solve $3x - 7 = 14$ for $x$."* $\rightarrow$ **Not a Proposition** (imperative command).
- **Item C**: *"$y^2 + 1 = 0$ for real $y$."* $\rightarrow$ **False Proposition** (for any $y \in \mathbb{R}$, $y^2 \ge 0$, so $y^2 + 1 \ge 1 \ne 0$).
- **Item D**: *"This sentence is false."* $\rightarrow$ **Not a Proposition** (self-referential Liar Paradox).

---

### 🔄 Boardwork 2: Negate Without Using "Not"
- **Statement 1**: *"Every integer divisible by $4$ is even."*
  > → *Negation*: **"Some integer divisible by $4$ is odd."**
- **Statement 2**: *"Some prime number is divisible by $6$."*
  > → *Negation*: **"Every prime number is indivisible by $6$."** *(or "No prime number is divisible by $6$.")*
- **Statement 3**: *"$x > 0$ and $y \le 3$."* *(Apply De Morgan's Law)*
  > → *Negation*: **"$x \le 0$ or $y > 3$."**
- **Statement 4**: *"Either $a$ divides $b$ or $a$ divides $c$."* *(Apply De Morgan's Law)*
  > → *Negation*: **"$a$ fails to divide $b$ and $a$ fails to divide $c$."** *(or "Neither $a$ divides $b$ nor $a$ divides $c$.")*

---

### ⚖️ Boardwork 3: Evaluate Compound Truth Values
- ⤷ **Atomic Assignments**:
  - $P$: *"15 is a prime number."* $\rightarrow$ **$F$** ($15 = 3 \times 5$)
  - $Q$: *"3 divides 18."* $\rightarrow$ **$T$** ($18 = 3 \times 6$)
  - $R$: *"0 is an even integer."* $\rightarrow$ **$T$** ($0 = 2 \times 0$)
- ⤷ **Evaluations**:
  1. $(P \wedge Q) \vee R = (F \wedge T) \vee T = F \vee T \rightarrow$ **$T$**
  2. $\neg(P \vee \neg Q) \wedge R = \neg(F \vee F) \wedge T = T \wedge T \rightarrow$ **$T$**
  3. $(\neg P \wedge Q) \vee (P \wedge \neg R) = (T \wedge T) \vee (F \wedge F) = T \vee F \rightarrow$ **$T$**

---

### ➡️ Boardwork 4: Analyse Conditional Statements
- ⤷ **Part A — Truth Classification**:
  - *"If $7$ is even, then $7 + 1 = 9$."* ($F \rightarrow F$) $\rightarrow$ **Vacuously True**
  - *"If $7$ is odd, then $7^2 = 49$."* ($T \rightarrow T$) $\rightarrow$ **True**
  - *"If $2 + 2 = 4$, then $5$ divides $12$."* ($T \rightarrow F$) $\rightarrow$ **False**
- ⤷ **Part B — Rewrite Without "If–Then" ($\neg A \vee B$)**:
  - *"If $x > 2$ and $y > 3$, then $xy > 6$."* $\rightarrow$ **"$x \le 2$ or $y \le 3$ or $xy > 6$."**
  - *"If $n$ is odd, then $n^2$ is odd."* $\rightarrow$ **"$n$ is even or $n^2$ is odd."**

---

### 🔀 Boardwork 5: Converse & Contrapositive
1. **"If $x > 0$ and $y > 0$, then $x + y > 0$."**
   - ↳ **Converse**: *"If $x + y > 0$, then $x > 0$ and $y > 0$."* $\rightarrow$ **False** (Counterexample: $x = 5, y = -2$).
   - ↳ **Contrapositive**: *"If $x + y \le 0$, then $x \le 0$ or $y \le 0$."*
2. **"If $x$ divides $y$, then $x$ divides $3y$."**
   - ↳ **Converse**: *"If $x$ divides $3y$, then $x$ divides $y$."* $\rightarrow$ **False** (Counterexample: $x = 3, y = 2 \implies 3 \mid 6$, yet $3 \nmid 2$).
   - ↳ **Contrapositive**: *"If $x$ does not divide $3y$, then $x$ does not divide $y$."*
3. **"If $x$ is even, then $x + 1$ is odd and $x + 2$ is even."**
   - ↳ **Converse**: *"If $x + 1$ is odd and $x + 2$ is even, then $x$ is even."* $\rightarrow$ **True** (Not false).
   - ↳ **Contrapositive**: *"If $x + 1$ is even or $x + 2$ is odd, then $x$ is odd."*

---

### ↔️ Boardwork 6: Biconditional Truth & Structure
- ⤷ **Task 1 (Symbolic Translation)**: Let $E$: *"A triangle is equilateral"*, $A$: *"All three interior angles equal $60^\circ$."*
  - **WFF**: $E \leftrightarrow A$

> [!example] 🧪 Step-by-Step Derivation — Task 2 Algebraic Proof
> $$\begin{aligned}
> (P \leftrightarrow Q) &\equiv (P \rightarrow Q) \wedge (Q \rightarrow P) && \text{(Biconditional Equivalence)} \\
> &\equiv (\neg P \vee Q) \wedge (\neg Q \vee P) && \text{(Material Implication)} \\
> &\equiv [(\neg P \vee Q) \wedge \neg Q] \vee [(\neg P \vee Q) \wedge P] && \text{(Distributive Law)} \\
> &\equiv [(\neg P \wedge \neg Q) \vee (Q \wedge \neg Q)] \vee [(\neg P \wedge P) \vee (Q \wedge P)] && \text{(Distributive Law)} \\
> &\equiv [(\neg P \wedge \neg Q) \vee \mathbf{F}] \vee [\mathbf{F} \vee (Q \wedge P)] && \text{(Complement Law)} \\
> &\equiv (\neg P \wedge \neg Q) \vee (Q \wedge P) && \text{(Identity Law)} \\
> &\equiv (P \wedge Q) \vee (\neg P \wedge \neg Q) && \text{(Commutative Law)}
> \end{aligned}$$

---

### 📊 Boardwork 7: Contrapositive Equivalence Truth Table

| $P$ | $Q$ | $P \rightarrow Q$ | $\neg Q \rightarrow \neg P$ | $(P \rightarrow Q) \leftrightarrow (\neg Q \rightarrow \neg P)$ |
| :-: | :-: | :-: | :-: | :-: |
| $T$ | $T$ | $T$ | $T$ | **$T$** |
| $T$ | $F$ | $F$ | $F$ | **$T$** |
| $F$ | $T$ | $T$ | $T$ | **$T$** |
| $F$ | $F$ | $T$ | $T$ | **$T$** |

- ⤷ **Verdict**: Every entry in the final column is $T$, proving this WFF is a ==Tautology==.

---

### 🧮 Boardwork 8: 3-Variable Formula Evaluation
- ⤷ **Parenthesised by Precedence**: $(((P \vee Q) \wedge (\neg R)) \rightarrow P)$

| Row | $P$ | $Q$ | $R$ | $P \vee Q$ | $\neg R$ | $(P \vee Q) \wedge \neg R$ | $((P \vee Q) \wedge \neg R) \rightarrow P$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | $T$ | $T$ | $T$ | $T$ | $F$ | $F$ | $T$ |
| 2 | $T$ | $T$ | $F$ | $T$ | $T$ | $T$ | $T$ |
| 3 | $T$ | $F$ | $T$ | $T$ | $F$ | $F$ | $T$ |
| 4 | $T$ | $F$ | $F$ | $T$ | $T$ | $T$ | $T$ |
| 5 | $F$ | $T$ | $T$ | $T$ | $F$ | $F$ | $T$ |
| **6** | **$F$** | **$T$** | **$F$** | **$T$** | **$T$** | **$T$** | **$F$** |
| 7 | $F$ | $F$ | $T$ | $F$ | $F$ | $F$ | $T$ |
| 8 | $F$ | $F$ | $F$ | $F$ | $T$ | $F$ | $T$ |

- ⤷ **False Row**: Evaluates to ==False strictly in Row 6== ($P = F, Q = T, R = F$).

---

### 🧬 Boardwork 9: Full Disjunctive Normal Form (DNF)
- ⤷ **Identify $T$-Output Rows**:
  - **Row 2** ($T, T, F$) $\rightarrow (P \wedge Q \wedge \neg R)$
  - **Row 5** ($F, T, T$) $\rightarrow (\neg P \wedge Q \wedge R)$
  - **Row 8** ($F, F, F$) $\rightarrow (\neg P \wedge \neg Q \wedge \neg R)$
- ⤷ **Full DNF**:
  $$f(P, Q, R) \equiv (P \wedge Q \wedge \neg R) \vee (\neg P \wedge Q \wedge R) \vee (\neg P \wedge \neg Q \wedge \neg R)$$

---

### 📐 Boardwork 10: Logic Gate Diagrams
1. **$F(x, y) = x \cdot \overline{y} + \overline{x} \cdot y$** *(2 NOTs, 2 ANDs, 1 OR)*:
```text
x ────┬───────────────[ AND ]───┐
      │              ┌──┘       │
      └──[ NOT ]──┐  │          ├───[ OR ]───> F(x,y)
                  │  │       ┌──┘
y ────┬──[ NOT ]──┼──┘       │
      │           │          │
      └───────────┴───[ AND ]┘
```
2. **$G(x, y, z) = (x + y) \cdot \overline{z}$** *(1 OR, 1 NOT, 1 AND)*:
```text
x ───────[ OR  ]────────┐
y ───────┘              ├───[ AND ]───> G(x,y,z)
                        │
z ───────[ NOT ]────────┘
```

---

### 🔍 Boardwork 11: Circuit Analysis
> [!warning] ⚠️ Missing Source Graphic
> The circuit diagram image for Boardwork 11 (Inputs: `A, B, C` $\rightarrow$ Output: `Z`) is not embedded in the PDF's text layer. To solve it on the board:
> 1. **Trace Left-to-Right**: Label the output wire of every single gate with its intermediate Boolean expression (e.g., $A \cdot B$, $\overline{C}$) until you reach $Z$.
> 2. **Build the 8-Row Truth Table**: List all $2^3 = 8$ combinations of $A, B, C$, add columns for each intermediate wire, and evaluate $Z$.

---

### ⚡ Boardwork 12: Gate Minimisation Challenge

> [!example] 🧪 Step-by-Step Derivation — 10 Operations to 2 Operations
> $$\begin{aligned}
> f(x, y, z) &= x + y \cdot z + z \cdot x \cdot \overline{y} + \overline{y} \cdot x \cdot z \\
> &= x + y \cdot z + x \cdot \overline{y} \cdot z + x \cdot \overline{y} \cdot z && \text{(Commutative Law)} \\
> &= x + y \cdot z + x \cdot (\overline{y} \cdot z) && \text{(Idempotent Law: } A + A = A \text{)} \\
> &= [x + x \cdot (\overline{y} \cdot z)] + y \cdot z && \text{(Associative & Commutative Laws)} \\
> &= x + y \cdot z && \text{(Absorption Law: } x + xA = x \text{)}
> \end{aligned}$$

- ⤷ **Minimised 2-Gate Circuit (1 AND + 1 OR)**:
```text
x ──────────────────────┐
                        ├───[ OR  ]───> f(x,y,z) = x + y*z
y ───────[ AND ]────────┘
z ───────┘
```