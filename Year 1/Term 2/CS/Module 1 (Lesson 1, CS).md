# 🏛️ Discrete Structures [CO1] — Lesson 1: Logic and Proofs

---

## 🧱 1. Propositional Logic & Atomic Statements

### 🔹 Core Fundamentals
- ⤷ **Proposition**: A [[#^def-declarative-sentence|declarative sentence]] that is ==strictly either True ($T$) or False ($F$)==, and never both or neither. ^def-proposition
  - ↳ **Declarative Sentence**: A statement that asserts a fact or claim (e.g., *"The sky is blue"*), as opposed to a question, command, or exclamation. ^def-declarative-sentence
  - ↳ **Truth Value**: The binary classification of a [[#^def-proposition|proposition]] as strictly **True ($T$)** or **False ($F$)**. ^def-truth-value
  - ↳ **Atomic Variables**: Uppercase letters ($P, Q, R$) representing basic, indivisible propositions that cannot be broken down into smaller logical claims. ^def-atomic-variables
  - ↳ **Well-Formed Formula (WFF)**: A grammatically valid compound logical expression constructed by combining [[#^def-atomic-variables|atomic variables]] with [[#🔗 2. The Five Logical Connectives & Truth Tables|logical connectives]] and proper parentheses. ^def-wff
  - ↳ **Law of Excluded Middle**: The foundational axiom stating that ==no statement can be both true and false simultaneously== (nor can it sit in a grey area in between). ^rule-excluded-middle
  > → *True Proposition ($T$)*: "$2 + 2 = 4$"
  > → *False Proposition ($F$)*: "All integers are even."
  > ❌ *Not a Proposition*: "$x + 1 = 5$" (contains an unbound [[#^def-open-variable|open variable]] $x$).

### 🔹 What Disqualifies a Sentence? (The 4 Non-Propositions)
1. **Imperatives (Commands)**: Instructions such as *"Solve $3x - 7 = 14$"* are actions to perform, not truth claims.
2. **Interrogatives (Questions)**: *"Is $7$ a prime number?"* requests information rather than asserting it.
3. **Open Sentences**: Statements containing an **open variable**—an unspecified placeholder (like $x$ in $x + 1 = 5$) whose missing value prevents a sentence from having a fixed [[#^def-truth-value|truth value]]—fluctuate between true and false depending on $x$. *(Note: Binding $x$ with a quantifier such as "for all real $x$" locks in a fixed truth value and turns it into a valid [[#^def-proposition|proposition]].)* ^def-open-variable
4. **Self-Referential Paradoxes**: Sentences such as *"This sentence is false"* trigger an infinite logical loop—if true, it must be false; if false, it must be true—directly violating the [[#^rule-excluded-middle|Law of Excluded Middle]]. ^trap-non-propositions

> [!tip] 💡 Intuition & Mental Model — The Courtroom Gavel Test
> Imagine a judge listening to the sentence in a courtroom. If the judge can immediately bang a gavel and rule **"True"** or **"False"** without asking *"Who is $x$?"* or *"Are you giving me an order?"*, you have a valid [[#^def-proposition|proposition]].

---

## 🔗 2. The Five Logical Connectives & Truth Tables

- ⤷ **Truth Table Size Rule**: For $n$ distinct [[#^def-atomic-variables|propositional variables]], a complete truth table always contains ==exactly $2^n$ rows==. ^rule-truth-table-size
  - ↳ *Why $2^n$?*: Each variable has $2$ possible states ($T$ or $F$). By the multiplication principle, $n$ independent variables yield $2 \times 2 \times \dots \times 2 = 2^n$ unique combinations.

### 🔹 Master Connectives Reference

| Connective  |        Symbol         | Formal Name                                      | Exact Truth Rule                                           |                                                                          |
| :---------- | :-------------------: | :----------------------------------------------- | :--------------------------------------------------------- | ------------------------------------------------------------------------ |
| **NOT**     |       $\neg P$        | Negation                                         | Inverts the [[#^def-truth-value                            | truth value]] of $P$ ($T \leftrightarrow F$).                            |
| **AND**     |     $P \wedge Q$      | Conjunction                                      | True ==only when both== $P$ and $Q$ are True.              |                                                                          |
| **OR**      |      $P \vee Q$       | Disjunction                                      | True when ==at least one== operand is True (inclusive OR). |                                                                          |
| **IF–THEN** |   $P \rightarrow Q$   | Conditional Statements ($P \rightarrow Q$)       | Conditional]]                                              | False ==only when== antecedent $P$ is True and consequent $Q$ is False.  |
| **IFF**     | $P \leftrightarrow Q$ | Biconditional Statements ($P \leftrightarrow Q$) | Biconditional]]                                            | True when $P$ and $Q$ share ==identical truth values== ($T,T$ or $F,F$). |

^ref-connectives

---

### 🔹 Conditional Statements ($P \rightarrow Q$)

> [!bug] 🚨 Lecture Material Discrepancy
> In the lecture truth table for $P \rightarrow Q$, Row 2 contains a typographical transposition printing `F T | F` instead of `T F | F`. Always follow the formal rule stated beneath the table: $P \rightarrow Q$ is False **only** when $P$ is True and $Q$ is False.

- ⤷ **Conditional ($P \rightarrow Q$)**: A compound [[#^def-proposition|proposition]] asserting that if $P$ holds, then $Q$ follows, where $P$ is the **Antecedent** (hypothesis/condition) and $Q$ is the **Consequent** (conclusion/result). ^def-conditional
  - ↳ **Vacuously True**: Occurs when the ==antecedent $P$ is False==. Because the condition was never met, the implication cannot be violated. ^def-vacuously-true
    > → *Example*: "If $1 = 2$, then $39 = 12$." ($F \rightarrow F \equiv T$)
  - ↳ **Trivially True**: Occurs when the ==consequent $Q$ is True==. Regardless of $P$, the conclusion already holds. ^def-trivially-true
    > → *Example*: "If $1 = 2$, then $2 + 2 = 4$." ($F \rightarrow T \equiv T$)
  - ↳ **Material Equivalence**: Every [[#^def-conditional|conditional]] can be rewritten without "If–Then" using negation and disjunction: ^rule-material-equivalence
    $$P \rightarrow Q \equiv \neg P \vee Q$$

> [!tip] 💡 Intuition & Mental Model — The Broken Promise Rule
> Treat $P \rightarrow Q$ as a promise: *"If you pass the exam ($P$), I will buy you dinner ($Q$)."*
> - You are **only a liar (False)** when your friend passes ($T$) and you refuse to buy dinner ($F$).
> - If they fail ($F$), your promise was never put to the test—whether you buy them dinner out of kindness ($T$) or not ($F$), you never broke your word, so you remain innocent (**True**).

#### 🔄 The Four Conditional Transformations (for $A \rightarrow B$)
- ⤷ **Original ($A \rightarrow B$)**: "$A$ is a sufficient condition for $B$"; "$B$ is a necessary condition for $A$."
- ⤷ **Converse ($B \rightarrow A$)**: Swaps $A$ and $B$. ==NOT logically equivalent== to the original. ^def-converse
- ⤷ **Inverse ($\neg A \rightarrow \neg B$)**: Negates both $A$ and $B$. ==NOT equivalent== to the original (it is equivalent to the [[#^def-converse|converse]]). ^def-inverse
- ⤷ **Contrapositive ($\neg B \rightarrow \neg A$)**: Swaps AND negates both. ==ALWAYS logically equivalent== to the original. ^def-contrapositive

---

### 🔹 Biconditional Statements ($P \leftrightarrow Q$)
- ⤷ **Biconditional ($P \leftrightarrow Q$)**: Read as *"$P$ if and only if $Q$"* ($P \text{ iff } Q$). It asserts that $P$ and $Q$ share ==identical [[#^def-truth-value|truth values]]==—both true or both false. ^def-biconditional
  - ↳ **Conjunction of Conditionals**: Formally equivalent to a two-way street of [[#^def-conditional|conditionals]]: ^rule-biconditional-equivalence
    $$(P \leftrightarrow Q) \equiv (P \rightarrow Q) \wedge (Q \rightarrow P)$$
  - ↳ **Proof Requirement**: Proving an `iff` statement strictly requires proving ==both the forward ($P \rightarrow Q$) and reverse ($Q \rightarrow P$) directions==.
  > → *Example*: "$x$ is odd iff $8 \mid (x^2 - 1)$." (Test $x = 3$: $3$ is odd and $8 \mid 8$ is True.)

---

### 🔹 Operator Precedence & Semantic Classifications
- ⤷ **Order of Operations (Highest to Lowest)**: ^rule-operator-precedence
  $$\neg \quad , \quad \wedge \quad , \quad \vee \quad , \quad \rightarrow \quad , \quad \leftrightarrow$$

> [!tip] 💡 Recall Hack — Precedence Mnemonic
> **N**ever **A**rgue **O**ver **I**mplied **B**iconditionals ($\neg , \wedge , \vee , \rightarrow , \leftrightarrow$).

- ⤷ **Truth Table Semantic Classifications**:
  - ↳ **Tautology**: A [[#^def-wff|WFF]] whose final column is ==100% True== across every single row. ^def-tautology
  - ↳ **Contradiction**: A [[#^def-wff|WFF]] whose final column is ==100% False== across every single row. ^def-contradiction
  - ↳ **Contingency**: A [[#^def-wff|WFF]] whose final column contains a ==mix of True and False== rows (e.g., $\neg P \rightarrow Q \wedge R$ evaluates to 5 True rows and 3 False rows). ^def-contingency

> [!check] 🔢 High-Yield Logical Equivalences (Must-Memorise)
> - **De Morgan's Laws**: $\neg(A \wedge B) \equiv \neg A \vee \neg B$ and $\neg(A \vee B) \equiv \neg A \wedge \neg B$ ^rule-de-morgan
> - **Distributive Laws**: $A \wedge (B \vee C) \equiv (A \wedge B) \vee (A \wedge C)$ and $A \vee (B \wedge C) \equiv (A \vee B) \wedge (A \vee C)$ ^rule-distributive
> - **Negation of a Conditional**: $\neg(A \rightarrow B) \equiv A \wedge \neg B$ *(negating an If–Then yields an AND statement, never another If–Then!)* ^rule-negate-conditional
> - **Quantifier Negation**: $\neg(\text{Every } x \text{ is } P) \equiv \text{Some } x \text{ is not } P$; $\neg(\text{Some } x \text{ is } P) \equiv \text{Every } x \text{ is not } P$ ^rule-quantifier-negation

---

## 🔌 3. Boolean Algebra & Digital Logic Gates

- ⤷ **Boolean Algebra**: The branch of algebra where variables take binary [[#^def-truth-value|truth values]] ($1 = \text{True}$, $0 = \text{False}$), using $+$ for `OR`, $\cdot$ for `AND`, and an overbar ($\overline{x}$) for `NOT`. ^def-boolean-algebra
- ⤷ **Physical Voltage Mapping**: Digital circuits execute [[#^def-boolean-algebra|Boolean algebra]] physically using ==High Voltage ($1 = \text{True}$)== and ==Low Voltage ($0 = \text{False}$)==.
- ⤷ **Logic Gate**: An elementary physical circuit component that executes a basic Boolean operation on one or more binary voltage signals: ^def-logic-gate
  - ↳ **AND Gate ($x \cdot y$)**: Outputs $1$ only when both inputs are $1$.
  - ↳ **OR Gate ($x + y$)**: Outputs $1$ if at least one input is $1$.
  - ↳ **NOT Gate ($\overline{x}$)**: Inverts a single binary signal ($0 \leftrightarrow 1$).
- ⤷ **Functional Completeness**: Either the set $\{\text{AND, OR, NOT}\}$ or the ==single gate $\{\text{NAND}\}$ alone== is sufficient to construct any possible digital [[#^def-logic-gate|logic circuit]]. ^def-functional-completeness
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

^ref-half-adder

### 🔹 Normal Forms & Boolean Simplification Laws
- ⤷ **Minterm**: An `AND` bundle ($\wedge$ or $\cdot$) containing every input variable in a single truth-table row—written **plain** ($P$) if $T$/$1$ and **negated** ($\neg P$ or $\overline{P}$) if $F$/$0$—acting as a ==strict checklist matching only that specific row==. ^def-minterm
- ⤷ **Full Disjunctive Normal Form (DNF)**: A canonical Boolean formula written as an ==`OR` ($\vee$) list of [[#^def-minterm|minterms]]== for every row where the function outputs $T$ ($1$). ^def-full-dnf

> [!check] 🔢 Boolean Simplification Toolkit & Full DNF Recipe
> - **Absorption Laws (#1 Simplification Weapon)**: $x + (x \cdot y) = x$ and $x \cdot (x + y) = x$ — deletes an entire paired term whenever ==one lone variable matches the same variable inside parentheses== with the opposite operator *(e.g., "VIP OR [VIP and suit]" collapses to just "VIP")*. ^rule-absorption
> - **Identity Laws**: $x + 0 = x$ and $x \cdot 1 = x$ — wiring a dead wire (`0`) into `OR` or a live wire (`1`) into `AND` ==passes $x$ through unchanged==. ^rule-identity
> - **Domination Laws**: $x + 1 = 1$ and $x \cdot 0 = 0$ — wiring a live wire (`1`) into `OR` locks the output at `1`, while wiring a dead wire (`0`) into `AND` ==forces the output to `0` forever==. ^rule-domination
> - **Idempotent Laws**: $x + x = x$ and $x \cdot x = x$ — feeding the ==exact same signal into both inputs== of an `AND` or `OR` gate changes nothing. ^rule-idempotent
> - **Complement Laws**: $x + \overline{x} = 1$ and $x \cdot \overline{x} = 0$ — pairing a signal with its inverse guarantees `1` in `OR` (*"raining OR not raining"*) and ==guarantees `0` in `AND`== (*"raining AND not raining"*). ^rule-complement
> - **3-Second Full DNF Recipe**: Circle every $T$ (or $1$) row in the output column (ignore all $F$/$0$ rows). For each circled row, write a [[#^def-minterm|minterm]] (`AND` bundle of all variables: plain if $T$, negated if $F$), then join all bundles with $\vee$ to form the [[#^def-full-dnf|Full DNF]]. ^method-full-dnf

---

## ✍️ 4. Worked Solutions: Boardworks 1 to 12

### 🧭 Boardwork 1: Classify Each Statement
- **Item A**: *"Every prime greater than $2$ is odd."* $\rightarrow$ **True [[#^def-proposition|Proposition]]** ($2$ is the sole even prime).
- **Item B**: *"Solve $3x - 7 = 14$ for $x$."* $\rightarrow$ **Not a Proposition** (imperative command — see [[#^trap-non-propositions|The 4 Non-Propositions]]).
- **Item C**: *"$y^2 + 1 = 0$ for real $y$."* $\rightarrow$ **False Proposition** (for any $y \in \mathbb{R}$, $y^2 \ge 0$, so $y^2 + 1 \ge 1 \ne 0$).
- **Item D**: *"This sentence is false."* $\rightarrow$ **Not a Proposition** (self-referential Liar Paradox violating the [[#^rule-excluded-middle|Law of Excluded Middle]]).

---

### 🔄 Boardwork 2: Negate Without Using "Not"
- **Statement 1**: *"Every integer divisible by $4$ is even."* (Apply [[#^rule-quantifier-negation|Quantifier Negation]])
  > → *Negation*: **"Some integer divisible by $4$ is odd."**
- **Statement 2**: *"Some prime number is divisible by $6$."* (Apply [[#^rule-quantifier-negation|Quantifier Negation]])
  > → *Negation*: **"Every prime number is indivisible by $6$."** *(or "No prime number is divisible by $6$.")*
- **Statement 3**: *"$x > 0$ and $y \le 3$."* (Apply [[#^rule-de-morgan|De Morgan's Law]])
  > → *Negation*: **"$x \le 0$ or $y > 3$."**
- **Statement 4**: *"Either $a$ divides $b$ or $a$ divides $c$."* (Apply [[#^rule-de-morgan|De Morgan's Law]])
  > → *Negation*: **"$a$ fails to divide $b$ and $a$ fails to divide $c$."** *(or "Neither $a$ divides $b$ nor $a$ divides $c$.")*

---

### ⚖️ Boardwork 3: Evaluate Compound Truth Values
- ⤷ **Atomic Assignments** (see [[#^def-atomic-variables|Atomic Variables]]):
  - $P$: *"15 is a prime number."* $\rightarrow$ **$F$** ($15 = 3 \times 5$)
  - $Q$: *"3 divides 18."* $\rightarrow$ **$T$** ($18 = 3 \times 6$)
  - $R$: *"0 is an even integer."* $\rightarrow$ **$T$** ($0 = 2 \times 0$)
- ⤷ **Evaluations** (using [[#^ref-connectives|Master Connectives Reference]]):
  1. $(P \wedge Q) \vee R = (F \wedge T) \vee T = F \vee T \rightarrow$ **$T$**
  2. $\neg(P \vee \neg Q) \wedge R = \neg(F \vee F) \wedge T = T \wedge T \rightarrow$ **$T$**
  3. $(\neg P \wedge Q) \vee (P \wedge \neg R) = (T \wedge T) \vee (F \wedge F) = T \vee F \rightarrow$ **$T$**

---

### ➡️ Boardwork 4: Analyse Conditional Statements
- ⤷ **Part A — Truth Classification**:
  - *"If $7$ is even, then $7 + 1 = 9$."* ($F \rightarrow F$) $\rightarrow$ **[[#^def-vacuously-true|Vacuously True]]**
  - *"If $7$ is odd, then $7^2 = 49$."* ($T \rightarrow T$) $\rightarrow$ **True** ([[#^def-conditional|Conditional]])
  - *"If $2 + 2 = 4$, then $5$ divides $12$."* ($T \rightarrow F$) $\rightarrow$ **False**
- ⤷ **Part B — Rewrite Without "If–Then" ([[#^rule-material-equivalence|Material Equivalence]]: $\neg A \vee B$)**:
  - *"If $x > 2$ and $y > 3$, then $xy > 6$."* $\rightarrow$ **"$x \le 2$ or $y \le 3$ or $xy > 6$."**
  - *"If $n$ is odd, then $n^2$ is odd."* $\rightarrow$ **"$n$ is even or $n^2$ is odd."**

---

### 🔀 Boardwork 5: Converse & Contrapositive
1. **"If $x > 0$ and $y > 0$, then $x + y > 0$."**
   - ↳ **[[#^def-converse|Converse]]**: *"If $x + y > 0$, then $x > 0$ and $y > 0$."* $\rightarrow$ **False** (Counterexample: $x = 5, y = -2$).
   - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x + y \le 0$, then $x \le 0$ or $y \le 0$."*
2. **"If $x$ divides $y$, then $x$ divides $3y$."**
   - ↳ **[[#^def-converse|Converse]]**: *"If $x$ divides $3y$, then $x$ divides $y$."* $\rightarrow$ **False** (Counterexample: $x = 3, y = 2 \implies 3 \mid 6$, yet $3 \nmid 2$).
   - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x$ does not divide $3y$, then $x$ does not divide $y$."*
3. **"If $x$ is even, then $x + 1$ is odd and $x + 2$ is even."**
   - ↳ **[[#^def-converse|Converse]]**: *"If $x + 1$ is odd and $x + 2$ is even, then $x$ is even."* $\rightarrow$ **True** (Not false).
   - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x + 1$ is even or $x + 2$ is odd, then $x$ is odd."*

---

### ↔️ Boardwork 6: Biconditional Truth & Structure
- ⤷ **Task 1 (Symbolic Translation)**: Let $E$: *"A triangle is equilateral"*, $A$: *"All three interior angles equal $60^\circ$."*
  - **[[#^def-wff|WFF]]**: $E \leftrightarrow A$ ([[#^def-biconditional|Biconditional]])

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

- ⤷ **Verdict**: Every entry in the final column is $T$, proving this [[#^def-wff|WFF]] is a ==[[#^def-tautology|Tautology]]== (confirming that a [[#^def-conditional|conditional]] and its [[#^def-contrapositive|contrapositive]] are always logically equivalent).

---

### 🧮 Boardwork 8: 3-Variable Formula Evaluation
- ⤷ **Parenthesised by [[#^rule-operator-precedence|Operator Precedence]]**: $(((P \vee Q) \wedge (\neg R)) \rightarrow P)$ (contains $2^3 = 8$ rows per the [[#^rule-truth-table-size|Truth Table Size Rule]])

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

- ⤷ **False Row**: Evaluates to ==False strictly in Row 6== ($P = F, Q = T, R = F$), making this formula a [[#^def-contingency|contingency]].

---

### 🧬 Boardwork 9: Full Disjunctive Normal Form (DNF)
- ⤷ **Identify $T$-Output Rows** (build each [[#^def-minterm|minterm]] via the [[#^method-full-dnf|3-Second Full DNF Recipe]]):
  - **Row 2** ($T, T, F$) $\rightarrow (P \wedge Q \wedge \neg R)$
  - **Row 5** ($F, T, T$) $\rightarrow (\neg P \wedge Q \wedge R)$
  - **Row 8** ($F, F, F$) $\rightarrow (\neg P \wedge \neg Q \wedge \neg R)$
- ⤷ **[[#^def-full-dnf|Full DNF]]**:
  $$f(P, Q, R) \equiv (P \wedge Q \wedge \neg R) \vee (\neg P \wedge Q \wedge R) \vee (\neg P \wedge \neg Q \wedge \neg R)$$

---

### 📐 Boardwork 10: Logic Gate Diagrams
1. **$F(x, y) = x \cdot \overline{y} + \overline{x} \cdot y$** *(2 NOTs, 2 ANDs, 1 OR — see [[#^def-logic-gate|Logic Gates]])*:
```text
x ────┬───────────────[ AND ]───┐
      │              ┌──┘       │
      └──[ NOT ]──┐  │          ├───[ OR ]───> F(x,y)
                  │  │       ┌──┘
y ────┬──[ NOT ]──┼──┘       │
      │           │          │
      └───────────┴───[ AND ]┘