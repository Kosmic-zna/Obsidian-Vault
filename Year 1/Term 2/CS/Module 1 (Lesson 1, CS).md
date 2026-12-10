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
- ⤷ **Imperatives (Commands)**: Instructions such as *"Solve $3x - 7 = 14$"* are actions to perform, not truth claims.
- ⤷ **Interrogatives (Questions)**: *"Is $7$ a prime number?"* requests information rather than asserting it.
- ⤷ **Open Sentences**: Statements containing an **open variable**—an unspecified placeholder (like $x$ in $x + 1 = 5$) whose missing value prevents a sentence from having a fixed [[#^def-truth-value|truth value]]—fluctuate between true and false depending on $x$. *(Note: Binding $x$ with a quantifier such as "for all real $x$" locks in a fixed truth value and turns it into a valid [[#^def-proposition|proposition]].)* ^def-open-variable
- ⤷ **Self-Referential Paradoxes**: Sentences such as *"This sentence is false"* trigger an infinite logical loop—if true, it must be false; if false, it must be true—directly violating the [[#^rule-excluded-middle|Law of Excluded Middle]]. ^trap-non-propositions

> [!tip] 💡 Intuition & Mental Model — The Courtroom Gavel Test
> Imagine a judge listening to the sentence in a courtroom. If the judge can immediately bang a gavel and rule **"True"** or **"False"** without asking *"Who is $x$?"* or *"Are you giving me an order?"*, you have a valid [[#^def-proposition|proposition]].

---

## 🔗 2. The Five Logical Connectives & Truth Tables

- ⤷ **Truth Table Size Rule**: For $n$ distinct [[#^def-atomic-variables|propositional variables]], a complete truth table always contains ==exactly $2^n$ rows==. ^rule-truth-table-size
  - ↳ *Why $2^n$?*: Each variable has $2$ possible states ($T$ or $F$). By the multiplication principle, $n$ independent variables yield $2 \times 2 \times \dots \times 2 = 2^n$ unique combinations.

### 🔹 Master Connectives Reference

| Connective | Symbol | Formal Name | Exact Truth Rule |
| :--- | :---: | :--- | :--- |
| **NOT** | $\neg P$ | Negation | Inverts the truth value of $P$ ($T \leftrightarrow F$). |
| **AND** | $P \wedge Q$ | Conjunction | True ==only when both== $P$ and $Q$ are True. |
| **OR** | $P \vee Q$ | Disjunction | True when ==at least one== operand is True (inclusive OR). |
| **IF–THEN** | $P \rightarrow Q$ | Conditional | False ==only when== antecedent $P$ is True and consequent $Q$ is False. |
| **IFF** | $P \leftrightarrow Q$ | Biconditional | True when $P$ and $Q$ share ==identical truth values== ($T,T$ or $F,F$). |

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

#### 🔢 High-Yield Logical Equivalences (Must-Memorise)
- ⤷ **De Morgan's Laws**: $\neg(A \wedge B) \equiv \neg A \vee \neg B$ and $\neg(A \vee B) \equiv \neg A \wedge \neg B$ — ==distributing negation across parentheses flips `AND` into `OR` and `OR` into `AND`==. ^rule-de-morgan
- ⤷ **Distributive Laws**: $A \wedge (B \vee C) \equiv (A \wedge B) \vee (A \wedge C)$ and $A \vee (B \wedge C) \equiv (A \vee B) \wedge (A \vee C)$. ^rule-distributive
- ⤷ **Negation of a Conditional**: $\neg(A \rightarrow B) \equiv A \wedge \neg B$ — ==negating an If–Then yields an `AND` statement==, never another If–Then. ^rule-negate-conditional
- ⤷ **Quantifier Negation**: $\neg(\text{Every } x \text{ is } P) \equiv \text{Some } x \text{ is not } P$; $\neg(\text{Some } x \text{ is } P) \equiv \text{Every } x \text{ is not } P$. ^rule-quantifier-negation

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
- ⤷ **3-Second Full DNF Recipe**: Circle every $T$ (or $1$) row in the output column (ignore all $F$/$0$ rows); for each circled row, write a [[#^def-minterm|minterm]] (`AND` bundle of all variables: plain if $T$, negated if $F$), then ==join all bundles with $\vee$== to form the [[#^def-full-dnf|Full DNF]]. ^method-full-dnf

#### 🔢 Boolean Simplification Toolkit
- ⤷ **Absorption Laws (#1 Simplification Weapon)**: $x + (x \cdot y) = x$ and $x \cdot (x + y) = x$ — deletes an entire paired term whenever ==one lone variable matches the same variable inside parentheses== with the opposite operator *(e.g., "VIP OR [VIP and suit]" collapses to just "VIP")*. ^rule-absorption
- ⤷ **Identity Laws**: $x + 0 = x$ and $x \cdot 1 = x$ — wiring a dead wire (`0`) into `OR` or a live wire (`1`) into `AND` ==passes $x$ through unchanged==. ^rule-identity
- ⤷ **Domination Laws**: $x + 1 = 1$ and $x \cdot 0 = 0$ — wiring a live wire (`1`) into `OR` locks the output at `1`, while wiring a dead wire (`0`) into `AND` ==forces the output to `0` forever==. ^rule-domination
- ⤷ **Idempotent Laws**: $x + x = x$ and $x \cdot x = x$ — feeding the ==exact same signal into both inputs== of an `AND` or `OR` gate changes nothing. ^rule-idempotent
- ⤷ **Complement Laws**: $x + \overline{x} = 1$ and $x \cdot \overline{x} = 0$ — pairing a signal with its inverse guarantees `1` in `OR` (*"raining OR not raining"*) and ==guarantees `0` in `AND`== (*"raining AND not raining"*). ^rule-complement

---

## ✍️ 4. Practice Problems: Boardworks 1 to 10

### 🧭 Boardwork 1: Classify Each Statement

> [!example] 🧪 Boardwork 1 — Identifying Valid Propositions
> Classify each sentence as a **True Proposition**, **False Proposition**, or **Not a Proposition**:
> - **Item A**: *"Every prime greater than $2$ is odd."*
> - **Item B**: *"Solve $3x - 7 = 14$ for $x$."*
> - **Item C**: *"$y^2 + 1 = 0$ for real $y$."*
> - **Item D**: *"This sentence is false."*

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Item A**: **True [[#^def-proposition|Proposition]]** ($2$ is the sole even prime).
> - **Item B**: **Not a Proposition** (imperative command — see [[#^trap-non-propositions|The 4 Non-Propositions]]).
> - **Item C**: **False Proposition** (for any $y \in \mathbb{R}$, $y^2 \ge 0$, so $y^2 + 1 \ge 1 \ne 0$).
> - **Item D**: **Not a Proposition** (self-referential Liar Paradox violating the [[#^rule-excluded-middle|Law of Excluded Middle]]).

---

### 🔄 Boardwork 2: Negate Without Using "Not"

> [!example] 🧪 Boardwork 2 — Logical & Quantifier Negation
> Write the formal negation of each statement without using the word *"not"*:
> 1. *"Every integer divisible by $4$ is even."*
> 2. *"Some prime number is divisible by $6$."*
> 3. *"$x > 0$ and $y \le 3$."*
> 4. *"Either $a$ divides $b$ or $a$ divides $c$."*

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> 1. **"Some integer divisible by $4$ is odd."** *(Apply [[#^rule-quantifier-negation|Quantifier Negation]]: $\neg\forall \equiv \exists\neg$.)*
> 2. **"Every prime number is indivisible by $6$."** *(or "No prime number is divisible by $6$" via [[#^rule-quantifier-negation|Quantifier Negation]].)*
> 3. **"$x \le 0$ or $y > 3$."** *(Apply [[#^rule-de-morgan|De Morgan's Law]]: $\neg(A \wedge B) \equiv \neg A \vee \neg B$.)*
> 4. **"$a$ fails to divide $b$ and $a$ fails to divide $c$."** *(or "Neither $a$ divides $b$ nor $a$ divides $c$" via [[#^rule-de-morgan|De Morgan's Law]].)*

---

### ⚖️ Boardwork 3: Evaluate Compound Truth Values

> [!example] 🧪 Boardwork 3 — Truth-Value Substitution
> Given $P$: *"15 is a prime number"*, $Q$: *"3 divides 18"*, and $R$: *"0 is an even integer"*, evaluate:
> 1. $(P \wedge Q) \vee R$
> 2. $\neg(P \vee \neg Q) \wedge R$
> 3. $(\neg P \wedge Q) \vee (P \wedge \neg R)$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Atomic Assignments** (see [[#^def-atomic-variables|Atomic Variables]]):
>   - $P = \mathbf{F}$ ($15 = 3 \times 5$)
>   - $Q = \mathbf{T}$ ($18 = 3 \times 6$)
>   - $R = \mathbf{T}$ ($0 = 2 \times 0$)
> - **Evaluations** (using [[#^ref-connectives|Master Connectives Reference]]):
>   1. $(F \wedge T) \vee T = F \vee T \rightarrow$ **$T$**
>   2. $\neg(F \vee F) \wedge T = T \wedge T \rightarrow$ **$T$**
>   3. $(T \wedge T) \vee (F \wedge F) = T \vee F \rightarrow$ **$T$**

---

### ➡️ Boardwork 4: Analyse Conditional Statements

> [!example] 🧪 Boardwork 4 — Conditional Truth & Material Equivalence
> - **Part A — Classify Truth Values**:
>   1. *"If $7$ is even, then $7 + 1 = 9$."*
>   2. *"If $7$ is odd, then $7^2 = 49$."*
>   3. *"If $2 + 2 = 4$, then $5$ divides $12$."*
> - **Part B — Rewrite Without "If–Then"**:
>   1. *"If $x > 2$ and $y > 3$, then $xy > 6$."*
>   2. *"If $n$ is odd, then $n^2$ is odd."*

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Part A — Truth Classification**:
>   1. ($F \rightarrow F$) $\rightarrow$ **[[#^def-vacuously-true|Vacuously True]]**
>   2. ($T \rightarrow T$) $\rightarrow$ **True** ([[#^def-conditional|Conditional]])
>   3. ($T \rightarrow F$) $\rightarrow$ **False**
> - **Part B — Rewrite Using [[#^rule-material-equivalence|Material Equivalence]] ($\neg A \vee B$)**:
>   1. **"$x \le 2$ or $y \le 3$ or $xy > 6$."** *(Negating "$x > 2$ and $y > 3$" uses [[#^rule-de-morgan|De Morgan's Law]].)*
>   2. **"$n$ is even or $n^2$ is odd."**

---

### 🔀 Boardwork 5: Converse & Contrapositive

> [!example] 🧪 Boardwork 5 — Transforming Conditional Statements
> Write the **Converse** (and determine its truth value) and the **Contrapositive** for each statement:
> 1. *"If $x > 0$ and $y > 0$, then $x + y > 0$."*
> 2. *"If $x$ divides $y$, then $x$ divides $3y$."*
> 3. *"If $x$ is even, then $x + 1$ is odd and $x + 2$ is even."*

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> 4. **"If $x > 0$ and $y > 0$, then $x + y > 0$."**
>    - ↳ **[[#^def-converse|Converse]]**: *"If $x + y > 0$, then $x > 0$ and $y > 0$."* $\rightarrow$ **False** (Counterexample: $x = 5, y = -2$).
>    - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x + y \le 0$, then $x \le 0$ or $y \le 0$."*
> 5. **"If $x$ divides $y$, then $x$ divides $3y$."**
>    - ↳ **[[#^def-converse|Converse]]**: *"If $x$ divides $3y$, then $x$ divides $y$."* $\rightarrow$ **False** (Counterexample: $x = 3, y = 2 \implies 3 \mid 6$, yet $3 \nmid 2$).
>    - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x$ does not divide $3y$, then $x$ does not divide $y$."*
> 6. **"If $x$ is even, then $x + 1$ is odd and $x + 2$ is even."**
>    - ↳ **[[#^def-converse|Converse]]**: *"If $x + 1$ is odd and $x + 2$ is even, then $x$ is even."* $\rightarrow$ **True**.
>    - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x + 1$ is even or $x + 2$ is odd, then $x$ is odd."*

---

### ↔️ Boardwork 6: Biconditional Truth & Structure

> [!example] 🧪 Boardwork 6 — Symbolic Translation & Algebraic Proof
> - **Task 1**: Translate *"A triangle is equilateral if and only if all three interior angles equal $60^\circ$"* into a [[#^def-wff|WFF]].
> - **Task 2**: Prove algebraically that $(P \leftrightarrow Q) \equiv (P \wedge Q) \vee (\neg P \wedge \neg Q)$.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Task 1**: Let $E$: *"A triangle is equilateral"*, $A$: *"All three interior angles equal $60^\circ$."* $\rightarrow$ **$E \leftrightarrow A$** ([[#^def-biconditional|Biconditional]]).
> - **Task 2 Algebraic Proof**:
>   $$\begin{aligned}
>   (P \leftrightarrow Q) &\equiv (P \rightarrow Q) \wedge (Q \rightarrow P) && \text{(Biconditional Equivalence)} \\
>   &\equiv (\neg P \vee Q) \wedge (\neg Q \vee P) && \text{(Material Implication)} \\
>   &\equiv [(\neg P \vee Q) \wedge \neg Q] \vee [(\neg P \vee Q) \wedge P] && \text{(Distributive Law)} \\
>   &\equiv [(\neg P \wedge \neg Q) \vee (Q \wedge \neg Q)] \vee [(\neg P \wedge P) \vee (Q \wedge P)] && \text{(Distributive Law)} \\
>   &\equiv [(\neg P \wedge \neg Q) \vee \mathbf{F}] \vee [\mathbf{F} \vee (Q \wedge P)] && \text{(Complement Law)} \\
>   &\equiv (\neg P \wedge \neg Q) \vee (Q \wedge P) && \text{(Identity Law)} \\
>   &\equiv (P \wedge Q) \vee (\neg P \wedge \neg Q) && \text{(Commutative Law)}
>   \end{aligned}$$

---

### 📊 Boardwork 7: Contrapositive Equivalence Truth Table

> [!example] 🧪 Boardwork 7 — Proving Contrapositive Equivalence
> Construct a truth table for $(P \rightarrow Q) \leftrightarrow (\neg Q \rightarrow \neg P)$ and classify the formula as a [[#^def-tautology|Tautology]], [[#^def-contradiction|Contradiction]], or [[#^def-contingency|Contingency]].

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> | $P$ | $Q$ | $P \rightarrow Q$ | $\neg Q \rightarrow \neg P$ | $(P \rightarrow Q) \leftrightarrow (\neg Q \rightarrow \neg P)$ |
> | :-: | :-: | :-: | :-: | :-: |
> | $T$ | $T$ | $T$ | $T$ | **$T$** |
> | $T$ | $F$ | $F$ | $F$ | **$T$** |
> | $F$ | $T$ | $T$ | $T$ | **$T$** |
> | $F$ | $F$ | $T$ | $T$ | **$T$** |
>
> - **Verdict**: Every entry in the final column is $T$, proving this [[#^def-wff|WFF]] is a ==[[#^def-tautology|Tautology]]== (confirming that a [[#^def-conditional|conditional]] and its [[#^def-contrapositive|contrapositive]] are always logically equivalent).

---

### 🧮 Boardwork 8: 3-Variable Formula Evaluation

> [!example] 🧪 Boardwork 8 — Operator Precedence & 8-Row Truth Table
> Parenthesise $((P \vee Q) \wedge \neg R) \rightarrow P$ by [[#^rule-operator-precedence|Operator Precedence]], build its $2^3 = 8$ row truth table, and identify any row(s) where the formula evaluates to **False**.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Parenthesised Formula**: $(((P \vee Q) \wedge (\neg R)) \rightarrow P)$ (contains $2^3 = 8$ rows per the [[#^rule-truth-table-size|Truth Table Size Rule]]).
>
> | Row | $P$ | $Q$ | $R$ | $P \vee Q$ | $\neg R$ | $(P \vee Q) \wedge \neg R$ | $((P \vee Q) \wedge \neg R) \rightarrow P$ |
> | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
> | 1 | $T$ | $T$ | $T$ | $T$ | $F$ | $F$ | $T$ |
> | 2 | $T$ | $T$ | $F$ | $T$ | $T$ | $T$ | $T$ |
> | 3 | $T$ | $F$ | $T$ | $T$ | $F$ | $F$ | $T$ |
> | 4 | $T$ | $F$ | $F$ | $T$ | $T$ | $T$ | $T$ |
> | 5 | $F$ | $T$ | $T$ | $T$ | $F$ | $F$ | $T$ |
> | **6** | **$F$** | **$T$** | **$F$** | **$T$** | **$T$** | **$T$** | **$F$** |
> | 7 | $F$ | $F$ | $T$ | $F$ | $F$ | $F$ | $T$ |
> | 8 | $F$ | $F$ | $F$ | $F$ | $T$ | $F$ | $T$ |
>
> - **Verdict**: Evaluates to ==False strictly in Row 6== ($P = F, Q = T, R = F$), making this formula a [[#^def-contingency|contingency]].

---

### 🧬 Boardwork 9: Full Disjunctive Normal Form (DNF)

> [!example] 🧪 Boardwork 9 — Constructing Full DNF from True Rows
> Given a 3-variable function $f(P, Q, R)$ that outputs **True ($T$)** strictly on Row 2 ($T, T, F$), Row 5 ($F, T, T$), and Row 8 ($F, F, F$), write its [[#^def-full-dnf|Full Disjunctive Normal Form (DNF)]].

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Build Each [[#^def-minterm|Minterm]]** (via the [[#^method-full-dnf|3-Second Full DNF Recipe]]):
>   - **Row 2** ($T, T, F$) $\rightarrow (P \wedge Q \wedge \neg R)$
>   - **Row 5** ($F, T, T$) $\rightarrow (\neg P \wedge Q \wedge R)$
>   - **Row 8** ($F, F, F$) $\rightarrow (\neg P \wedge \neg Q \wedge \neg R)$
> - **[[#^def-full-dnf|Full DNF]]**:
>   $$f(P, Q, R) \equiv (P \wedge Q \wedge \neg R) \vee (\neg P \wedge Q \wedge R) \vee (\neg P \wedge \neg Q \wedge \neg R)$$

---

### 📐 Boardwork 10: Logic Gate Diagrams

> [!example] 🧪 Boardwork 10 — Drawing a Digital Circuit
> Sketch the [[#^def-logic-gate|logic gate]] diagram for $F(x, y) = x \cdot \overline{y} + \overline{x} \cdot y$ using NOT, AND, and OR gates.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Gate Inventory**: $2$ NOT gates, $2$ AND gates, $1$ OR gate (see [[#^def-logic-gate|Logic Gates]]):
> ```text
> x ────┬───────────────[ AND ]───┐
>       │              ┌──┘       │
>       └──[ NOT ]──┐  │          ├───[ OR ]───> F(x,y)
>                   │  │       ┌──┘
> y ────┬──[ NOT ]──┼──┘       │
>       │           │          │
>       └───────────┴───[ AND ]┘
> ```

---

# 🏛️ Discrete Structures [CO2] — Lesson 2: Sets

---

## 🧱 Describing Sets

- ⤷ **Set**: A well-defined collection of distinct items called **elements**; ==order and repetition never change a set== (e.g., $\{1, 2, 3\} = \{3, 1, 2\} = \{1, 2, 2, 3\}$). ^def-set
  - ↳ **Roster (Listing) Form**: Explicitly lists every [[#^def-set|element]] inside curly braces. ^def-roster-form
    > → *Example*: $V = \{a, e, i, o, u\}$
  - ↳ **Set-Builder Form**: Defines a [[#^def-set|set]] by stating the exact rule or property its elements must satisfy. ^def-set-builder
    > → *Example*: $E = \{x \mid x \text{ is an even number}\}$
  - ↳ **Membership Notation**: Uses $\in$ to assert inclusion ($a \in V$: *"$a$ is an element of $V$"*) and $\notin$ to assert exclusion ($b \notin V$: *"$b$ is not an element of $V$"*). ^def-membership
- ⤷ **Special & Standard Sets**:
  - ↳ **Empty Set ($\emptyset$ or $\{\}$)**: The unique [[#^def-set|set]] containing ==zero elements==. ^def-empty-set
  - ↳ **Natural Numbers ($\mathbb{N}$)**: $\{0, 1, 2, \dots\}$
  - ↳ **Integers ($\mathbb{Z}$)**: $\{\dots, -2, -1, 0, 1, 2, \dots\}$

---

## 📦 Subsets & Power Sets

- ⤷ **Subset ($A \subseteq B$)**: Holds when ==every element in $A$ is also inside $B$== (allowing $A = B$). ^def-subset
  - ↳ **Proper Subset ($A \subset B$)**: $A$ is a [[#^def-subset|subset]] of $B$, and $B$ contains ==at least one extra element== not in $A$ ($A \neq B$). ^def-proper-subset
  - ↳ **Universal Empty-Set Rule**: The [[#^def-empty-set|empty set]] is always a subset of every set ($\emptyset \subseteq A$). ^rule-empty-subset
- ⤷ **Power Set ($\mathcal{P}(A)$)**: The set containing ==all possible [[#^def-subset|subsets]] of $A$== (including $\emptyset$ and $A$ itself). ^def-power-set
  - ↳ **Power Set Count Formula**: A set with $n$ elements always yields ==$2^n$ subsets== and ==$2^n - 1$ [[#^def-proper-subset|proper subsets]]==. ^rule-power-set-size
  > → *Example*: For $\{1, 2\}$, $\mathcal{P}(\{1, 2\}) = \{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$ ($2^2 = 4$ subsets).

---

## 🔗 Set Operations

### 🔹 Master Set Operations Reference

| Operation | Symbol | Exact Rule |
| :--- | :---: | :--- |
| **Union** | $A \cup B$ | Combines ==all unique elements== from $A$ or $B$ (or both). |
| **Intersection** | $A \cap B$ | Keeps ==only elements found in both== $A$ and $B$. |
| **Difference** | $A - B$ | Elements in $A$ ==after removing== any elements belonging to $B$. |
| **Complement** | $A'$ | Everything in the Universal Set ($U$) ==outside of $A$==. |
| **Symmetric Difference (XOR)** | $A \oplus B$ | Elements in $A$ or $B$, ==but not both==: $(A - B) \cup (B - A)$. |

^ref-set-operations

---

## 🔢 Cardinality & Counting Rules

- ⤷ **Cardinality ($|S|$)**: The ==number of distinct elements== inside a [[#^def-set|set]] $S$. ^def-cardinality
  - ↳ **Inclusion-Exclusion Principle**: Prevents double-counting overlapping elements in a [[#^ref-set-operations|union]]: ^rule-inclusion-exclusion
    $$|A \cup B| = |A| + |B| - |A \cap B|$$
  - ↳ **Difference Rule**: Counts elements exclusive to $A$ by stripping away the [[#^ref-set-operations|intersection]]: ^rule-difference-count
    $$|A - B| = |A| - |A \cap B|$$
- ⤷ **Infinite Set Classifications**:
  - ↳ **Countably Infinite**: Infinite sets whose elements can be listed 1-by-1 (e.g., $\mathbb{N}$ and $\mathbb{Z}$). ^def-countably-infinite
  - ↳ **Uncountable**: Infinite sets too dense to list 1-by-1 (e.g., Real Numbers $\mathbb{R}$). ^def-uncountable

---

## 🧮 Matrices & Set Membership Tables

- ⤷ **Matrix**: A rectangular grid of numbers arranged into $m$ rows and $n$ columns (dimensions $m \times n$). ^def-matrix
  - ↳ **Matrix Addition**: Adds entries in matching positions; ==requires identical dimensions==. ^rule-matrix-addition
  - ↳ **Matrix Multiplication**: Multiplies each row of the first [[#^def-matrix|matrix]] by each column of the second and sums the products; ==requires columns of $A =$ rows of $B$== (and is **not** commutative: $AB \neq BA$). ^rule-matrix-multiplication
- ⤷ **Zero-One (Boolean) Matrix**: Represents [[#^def-membership|set membership]] in binary—using `1` if an element belongs to a set and `0` if it does not—so [[#^ref-set-operations|union]] maps to entrywise `OR` and intersection maps to entrywise `AND`. ^def-boolean-matrix

---

## 🤖 Real-World & AI/ML Applications

- ⤷ **Databases & SQL**: Database tables operate as [[#^def-set|sets]]; `UNION`, `INTERSECT`, and `EXCEPT` mirror [[#^ref-set-operations|set operations]] to filter query results.
- ⤷ **Search Engines**: Querying `"cats AND dogs"` computes the [[#^ref-set-operations|intersection]] of web pages matching both keywords.
- ⤷ **App Permissions**: Access-control systems merge allowed actions via **union** and strip restricted actions via **difference**.
- ⤷ **Disjoint Train/Test Splits**: Training data ($D_{\text{train}}$) and testing data ($D_{\text{test}}$) must have ==zero overlap ($D_{\text{train}} \cap D_{\text{test}} = \emptyset$)== to prevent **data leakage** (the model memorising test answers). ^def-disjoint-split
- ⤷ **Jaccard Similarity**: Measures overlap between two sets (such as user preferences in recommendation engines): ^def-jaccard-similarity
  $$J(A, B) = \frac{|A \cap B|}{|A \cup B|}$$
- ⤷ **Intersection over Union (IoU)**: A computer-vision metric that scores object-detection accuracy by dividing the overlapping area of predicted and actual bounding boxes by their total combined area. ^def-iou
- ⤷ **AI Classifier Evaluation (Spam Filter Model)**: Maps actual spam ($A$) and predicted spam ($P$) onto four [[#^ref-set-operations|set regions]]: ^def-classifier-regions
  - ↳ **True Positives ($A \cap P$)**: Actual spam correctly flagged as spam.
  - ↳ **False Negatives ($A - P$)**: Actual spam missed by the AI.
  - ↳ **False Positives ($P - A$)**: Normal emails wrongly flagged as spam.
  - ↳ **True Negatives ($(A \cup P)'$)**: Normal emails safely delivered.

---

## ✍️ Practice Problems: Boardworks & Seatworks

### 📝 Boardwork 1: Roster & Set-Builder Forms

> [!example] 🧪 Boardwork 1 — Translating Set Notations
> - **Write in [[#^def-roster-form|Roster (List) Form]]**:
>   - $A = \{x \mid x \text{ is a positive integer less than } 7\}$
>   - $B = \{x \mid x \text{ is a distinct letter in "MATHEMATICS"}\}$
>   - $C = \{x \mid x \text{ is a positive factor of } 18\}$
> - **Write in [[#^def-set-builder|Set-Builder Form]]**:
>   - $D = \{2, 4, 6, 8, 10\}$
>   - $E = \{1, 4, 9, 16, 25, 36\}$
>   - $F = \{5, 10, 15, 20, 25, \dots\}$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **[[#^def-roster-form|Roster Form]]**:
>   - $A = \{1, 2, 3, 4, 5, 6\}$
>   - $B = \{\text{M}, \text{A}, \text{T}, \text{H}, \text{E}, \text{I}, \text{C}, \text{S}\}$ *(duplicates dropped per [[#^def-set|Set]] definition)*
>   - $C = \{1, 2, 3, 6, 9, 18\}$
> - **[[#^def-set-builder|Set-Builder Form]]**:
>   - $D = \{x \mid x \text{ is an even positive integer } \le 10\}$
>   - $E = \{x^2 \mid x \in \mathbb{Z}, 1 \le x \le 6\}$
>   - $F = \{5x \mid x \in \mathbb{Z}^+\}$

---

### 📦 Boardwork 2: Membership, Subsets & Power Sets

> [!example] 🧪 Boardwork 2 — Testing Membership & Counting Subsets
> - **Membership & Subsets**: Let $S = \{2, 4, 6\}$. Decide whether each claim is True or False: $2 \in S$, $\{2\} \in S$, $\{2, 6\} \subseteq S$, $\emptyset \subseteq S$.
> - **Power Set Construction**: Write out the complete [[#^def-power-set|power set]] of $T = \{x, y, z\}$ and verify the count using $2^n$.
> - **Proper Subsets**: How many [[#^def-proper-subset|proper subsets]] does a set with $5$ elements have? Explain why.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Membership & Subsets**:
>   - $2 \in S$: **True** ($2$ is an element of $S$ — see [[#^def-membership|Membership Notation]]).
>   - $\{2\} \in S$: **False** ($\{2\}$ is a [[#^def-subset|subset]], not an element).
>   - $\{2, 6\} \subseteq S$: **True** (both $2$ and $6$ are inside $S$).
>   - $\emptyset \subseteq S$: **True** (per the [[#^rule-empty-subset|Universal Empty-Set Rule]]).
> - **Power Set Construction**:
>   - $\mathcal{P}(T) = \{\emptyset, \{x\}, \{y\}, \{z\}, \{x, y\}, \{x, z\}, \{y, z\}, \{x, y, z\}\}$
>   - Count verification: $2^3 = 8$ subsets (via [[#^rule-power-set-size|Power Set Count Formula]]).
> - **Proper Subsets**:
>   - $2^5 - 1 = 32 - 1 = \mathbf{31\text{ proper subsets}}$ (subtract $1$ because the set itself is a subset, not a *proper* subset).

---

### 🔗 Boardwork 3: Evaluate Set Operations

> [!example] 🧪 Boardwork 3 — Computing Set Expressions
> Let $U = \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$, $A = \{1, 3, 5, 7, 9\}$, and $B = \{1, 2, 3, 4, 5\}$. Find:
> - $A \cup B$ and $A \cap B$
> - $A - B$ and $B - A$
> - $A'$ and $(A \cup B)'$
> - $A \oplus B$ (items in $A$ or $B$, but not both)

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> *(Using [[#^ref-set-operations|Master Set Operations Reference]]:)*
> - $A \cup B = \{1, 2, 3, 4, 5, 7, 9\}$ | $A \cap B = \{1, 3, 5\}$
> - $A - B = \{7, 9\}$ | $B - A = \{2, 4\}$
> - $A' = \{2, 4, 6, 8, 10\}$ | $(A \cup B)' = \{6, 8, 10\}$
> - $A \oplus B = \{2, 4, 7, 9\}$

---

### 🎨 Boardwork 4: Shading 3-Set Venn Diagrams

> [!example] 🧪 Boardwork 4 — Visualising 3-Set Regions
> Identify the exact region shaded for each expression on a three-circle Venn diagram ($A, B, C$):
> - $(A \cap B) - C$
> - $A \cap (B \cup C)$
> - $(A \cup B \cup C)'$

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **$(A \cap B) - C$**: Shade **only** the lens-shaped overlap between $A$ and $B$ that sits *outside* circle $C$.
> - **$A \cap (B \cup C)$**: Shade the parts of circle $A$ that overlap with circle $B$, circle $C$, or both (the three inner overlap petals inside $A$).
> - **$(A \cup B \cup C)'$**: Shade the **entire rectangular background** outside all three circles.

---

### 🔢 Boardwork 5: Counting Problems

> [!example] 🧪 Boardwork 5 — Inclusion-Exclusion & Minimum Overlap
> - **Coding Languages**: Out of $40$ students in a lab, $25$ know Python, $19$ know Java, and $8$ know both languages. Find: (a) Python or Java, (b) Python only, (c) Neither.
> - **Minimum Overlap**: A survey shows $70\%$ of students visited a museum and $80\%$ visited a science centre. At least what percentage visited **both** places?

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Coding Languages** ($|U|=40, |P|=25, |J|=19, |P \cap J|=8$):
>   - **Python or Java** ([[#^rule-inclusion-exclusion|Inclusion-Exclusion Principle]]): $|P \cup J| = 25 + 19 - 8 = \mathbf{36}$
>   - **Python only** ([[#^rule-difference-count|Difference Rule]]): $|P - J| = 25 - 8 = \mathbf{17}$
>   - **Neither**: $40 - 36 = \mathbf{4}$
> - **Minimum Overlap** ($|M| = 70\%, |S| = 80\%$):
>   - Maximum possible union is $100\%$, so $|M \cap S| \ge 70\% + 80\% - 100\% = \mathbf{50\%}$.

---

### 🍰 Seatwork 6: Cafeteria Dessert Survey

> [!example] 🧪 Seatwork 6 — 3-Set Venn Diagram Breakdown
> A lunch survey of $100$ students recorded dessert choices: $45$ ate ice cream ($I$), $38$ ate cake ($C$), and $30$ ate fruit ($F$). Furthermore, $15$ ate $I \ \& \ C$, $12$ ate $I \ \& \ F$, $10$ ate $C \ \& \ F$, and $5$ ate all three.
> - Find the [[#^def-cardinality|count]] in each of the 8 Venn diagram regions.
> - Determine how many students ate **only ice cream**.
> - Determine how many students skipped dessert completely.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **8 Venn Diagram Regions (working inside-out)**:
>   - All three ($I \cap C \cap F$): **$5$**
>   - $I$ & $C$ only: $15 - 5 = \mathbf{10}$
>   - $I$ & $F$ only: $12 - 5 = \mathbf{7}$
>   - $C$ & $F$ only: $10 - 5 = \mathbf{5}$
>   - Ice Cream only: $45 - (10 + 7 + 5) = \mathbf{23}$
>   - Cake only: $38 - (10 + 5 + 5) = \mathbf{18}$
>   - Fruit only: $30 - (7 + 5 + 5) = \mathbf{13}$
>   - Neither (outside all circles): $100 - (23 + 18 + 13 + 10 + 7 + 5 + 5) = \mathbf{19}$
> - **Only ice cream**: **$23\text{ students}$**
> - **Skipped dessert completely**: **$19\text{ students}$**

---

### 🧮 Boardwork 7: Matrix Operations

> [!example] 🧪 Boardwork 7 — Addition & Multiplication
> Given $A = \begin{bmatrix} 3 & 1 \\ 0 & 2 \end{bmatrix}$, $B = \begin{bmatrix} 4 & -1 \\ 2 & 5 \end{bmatrix}$, and $C = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 4 \end{bmatrix}$:
> - Compute $A + B$ and $2A - B$.
> - Compute $AB$ and $BA$. Are they equal?
> - Compute the $2 \times 3$ product $AC$.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **$A + B$ and $2A - B$** (via [[#^rule-matrix-addition|Matrix Addition]]):
>   - $A + B = \begin{bmatrix} 3+4 & 1+(-1) \\ 0+2 & 2+5 \end{bmatrix} = \begin{bmatrix} 7 & 0 \\ 2 & 7 \end{bmatrix}$
>   - $2A - B = \begin{bmatrix} 6 & 2 \\ 0 & 4 \end{bmatrix} - \begin{bmatrix} 4 & -1 \\ 2 & 5 \end{bmatrix} = \begin{bmatrix} 2 & 3 \\ -2 & -1 \end{bmatrix}$
> - **$AB$ vs $BA$** (via [[#^rule-matrix-multiplication|Matrix Multiplication]]):
>   - $AB = \begin{bmatrix} 3(4)+1(2) & 3(-1)+1(5) \\ 0(4)+2(2) & 0(-1)+2(5) \end{bmatrix} = \begin{bmatrix} 14 & 2 \\ 4 & 10 \end{bmatrix}$
>   - $BA = \begin{bmatrix} 4(3)+(-1)(0) & 4(1)+(-1)(2) \\ 2(3)+5(0) & 2(1)+5(2) \end{bmatrix} = \begin{bmatrix} 12 & 2 \\ 6 & 12 \end{bmatrix}$
>   - **Are they equal?** **No** ($AB \ne BA$; matrix multiplication is not commutative).
> - **$2 \times 3$ product $AC$**:
>   - $AC = \begin{bmatrix} 3(1)+1(3) & 3(2)+1(1) & 3(0)+1(4) \\ 0(1)+2(3) & 0(2)+2(1) & 0(0)+2(4) \end{bmatrix} = \begin{bmatrix} 6 & 7 & 4 \\ 6 & 2 & 8 \end{bmatrix}$

---

### 💻 Boardwork 8: Binary Set-Membership Matrix

> [!example] 🧪 Boardwork 8 — Bitwise Set Operations
> Given Universe $U = \{1, 2, 3, 4, 5\}$, with $A = \{1, 3, 5\}$ and $B = \{2, 3, 4\}$:
> - Fill in `1` (in set) or `0` (not in set) for Row A and Row B (see [[#^def-boolean-matrix|Zero-One Matrix]]).
> - Write the binary row for $A \cup B$ using entrywise `OR`.
> - Write the binary row for $A \cap B$ using entrywise `AND`.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> | Set \ Element | 1 | 2 | 3 | 4 | 5 |
> | :--- | :---: | :---: | :---: | :---: | :---: |
> | **Row A** | `1` | `0` | `1` | `0` | `1` |
> | **Row B** | `0` | `1` | `1` | `1` | `0` |
> | **$A \cup B$ (OR)** | `1` | `1` | `1` | `1` | `1` |
> | **$A \cap B$ (AND)** | `0` | `0` | `1` | `0` | `0` |

---

### 🗄️ Seatwork 9: School Club Database Queries

> [!example] 🧪 Seatwork 9 — Relational Set Filtering
> Given table records `(Maya, Robotics, 11)`, `(Liam, Drama, 10)`, `(Maya, Drama, 11)`, `(Noah, Robotics, 12)`, `(Chloe, Chess, 11)`, evaluate:
> - $\text{Robotics} \cap \text{Drama}$ (students in both clubs)
> - $(\text{Robotics} \cup \text{Chess}) - \text{Drama}$
> - Students in Grade 11 who are NOT in Robotics

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Extracted Sets**: $\text{Robotics} = \{\text{Maya}, \text{Noah}\}$, $\text{Drama} = \{\text{Liam}, \text{Maya}\}$, $\text{Chess} = \{\text{Chloe}\}$, $\text{Grade 11} = \{\text{Maya}, \text{Chloe}\}$.
> - **$\text{Robotics} \cap \text{Drama}$**: $\{\text{Maya}\}$
> - **$(\text{Robotics} \cup \text{Chess}) - \text{Drama}$**: $\{\text{Maya}, \text{Noah}, \text{Chloe}\} - \{\text{Liam}, \text{Maya}\} = \{\text{Noah}, \text{Chloe}\}$
> - **Grade 11 NOT in Robotics**: $\{\text{Maya}, \text{Chloe}\} - \{\text{Maya}, \text{Noah}\} = \{\text{Chloe}\}$

---

### 🎵 Boardwork 10: Music Recommendation Score

> [!example] 🧪 Boardwork 10 — Jaccard Similarity & Recommendations
> Given $\text{Alex} = \{S1, S2, S3, S4, S5\}$, $\text{Sam} = \{S3, S4, S5, S6, S7\}$, and $\text{Taylor} = \{S1, S5, S8\}$:
> - Compute [[#^def-jaccard-similarity|Jaccard Similarity]] $J(\text{Alex}, \text{Sam})$ and $J(\text{Alex}, \text{Taylor})$.
> - Identify which listener is a closer match to Alex.
> - Using [[#^ref-set-operations|set difference]], determine which songs the AI should recommend to Alex from that closer match.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **[[#^def-jaccard-similarity|Jaccard Similarities]]**:
>   - $J(\text{Alex}, \text{Sam}) = \frac{|\{S3, S4, S5\}|}{|\{S1, S2, S3, S4, S5, S6, S7\}|} = \frac{3}{7} \approx \mathbf{42.9\%}$
>   - $J(\text{Alex}, \text{Taylor}) = \frac{|\{S1, S5\}|}{|\{S1, S2, S3, S4, S5, S8\}|} = \frac{2}{6} = \frac{1}{3} \approx \mathbf{33.3\%}$
> - **Closer match**: **Sam** ($42.9\% > 33.3\%$).
> - **Recommended songs ($\text{Sam} - \text{Alex}$)**: $\{S6, S7\}$

---

### 🚗 Seatwork 11: Self-Driving Car Vision Accuracy

> [!example] 🧪 Seatwork 11 — Intersection over Union (IoU)
> Suppose $|A| = 150\text{ grid squares}$, $|P| = 170\text{ grid squares}$, and their overlap $|A \cap P| = 90\text{ grid squares}$:
> - Find the total combined area $|A \cup P|$.
> - Compute the [[#^def-iou|Intersection over Union]]: $\text{IoU} = \frac{|A \cap P|}{|A \cup P|}$.
> - If the safety threshold requires $\text{IoU} \ge 0.50$, determine whether this detection passes.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Total combined area ($|A \cup P|$)** (via [[#^rule-inclusion-exclusion|Inclusion-Exclusion Principle]]): $150 + 170 - 90 = \mathbf{230\text{ grid squares}}$
> - **[[#^def-iou|Intersection over Union ($\text{IoU}$)]]**: $\frac{90}{230} \approx \mathbf{0.391}$ (or $39.1\%$)
> - **Safety threshold check ($\text{IoU} \ge 0.50$)**: **No, it fails** ($0.391 < 0.50$).

---

### 🛡️ Boardwork 12: AI Dataset Audit & Matrix Check

> [!example] 🧪 Boardwork 12 — Detecting Data Leakage
> An image dataset $U = \{\text{img1}, \text{img2}, \text{img3}, \text{img4}, \text{img5}, \text{img6}\}$ is split into Training set $T = \{\text{img1}, \text{img2}, \text{img3}, \text{img4}\}$ and Validation set $V = \{\text{img4}, \text{img5}, \text{img6}\}$:
> - Find the data leakage set $T \cap V$ (see [[#^def-disjoint-split|Disjoint Train/Test Splits]]).
> - Write the $2 \times 6$ [[#^def-boolean-matrix|binary membership matrix]] for $T$ and $V$.
> - Find $(T \cup V)'$ to check if any image was left out.

> [!check]- ✅ Reveal Answer & Intuitive Walkthrough
> - **Data leakage ($T \cap V$)**: $\{\text{img4}\}$ (leakage occurred because `img4` sits in both sets).
> - **$2 \times 6$ Binary Membership Matrix**:
>   $$M = \begin{bmatrix} 1 & 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 & 1 \end{bmatrix}$$
> - **Left-out images ($(T \cup V)'$)**: $\emptyset$ (no images were left out; all 6 images are covered).
