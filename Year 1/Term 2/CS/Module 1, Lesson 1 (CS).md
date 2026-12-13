# 🏛️ Discrete Structures [CO1] — Lesson 1: Logic and Proofs (Expanded)

> [!info] 📚 Source Integration
> This reviewer combines your **Lecture PPT Notes** with supplemental material from **James L. Hein, *Discrete Structures, Logic, and Computability* (4th Ed.)**—specifically **Section 1.1** (*A Proof Primer*), **Sections 6.1–6.2** (*Propositional Calculus*), and **Section 9.2** (*Boolean Algebra & Digital Circuits*).

---

## 🧱 1. Propositional Logic, Atomic Statements & Arguments

### 🔹 Core Fundamentals

- ⤷ **Proposition**: A [[#^def-declarative-sentence|declarative sentence]] that is ==strictly either True ($T$) or False ($F$)==, and never both or neither. ^def-proposition
  - ↳ **Declarative Sentence**: A statement that asserts a fact or claim (e.g., *"The sky is blue"*), as opposed to a question, command, or exclamation. ^def-declarative-sentence
  - ↳ **Truth Value**: The binary classification of a [[#^def-proposition|proposition]] as strictly **True ($T$)** or **False ($F$)**. ^def-truth-value
  - ↳ **Atomic Variables**: Uppercase letters ($P, Q, R$) representing basic, indivisible propositions that cannot be broken down into smaller logical claims. ^def-atomic-variables
  - ↳ **Logical Constants**: Fixed truth symbols ($T$/$\text{True}$/$1$ and $F$/$\text{False}$/$0$) as opposed to variable placeholders ($P, Q, X$). ^def-logical-constants
  - ↳ **Well-Formed Formula (WFF)**: A grammatically valid compound logical expression constructed by combining [[#^def-atomic-variables|atomic variables]] or [[#^def-logical-constants|truth symbols]] with [[#🔗 2. The Five Logical Connectives & Truth Tables|logical connectives]] and proper parentheses. ^def-wff
  - ↳ **Law of Excluded Middle**: The foundational axiom of two-valued logic stating that ==no statement can be both true and false simultaneously== (nor can it sit in a grey area in between). ^rule-excluded-middle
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

### 🔹 Arguments & Validity *(Ebook §6.1)*

- ⤷ **Argument**: A finite sequence of statements called **premises** followed by a single statement called the **conclusion** (often introduced by *"Therefore," "So," "Thus,"* or *"Hence"*). ^def-argument
- ⤷ **Valid Argument**: An [[#^def-argument|argument]] where, assuming all premises are True, the conclusion is forced to be True. *(Validity depends on logical structure, not whether the premises are factually true in the real world.)* ^def-valid-argument
- ⤷ **Modus Ponens ("Mode That Affirms")**: The most fundamental rule of inference—if $A$ is True and $A \rightarrow B$ is True, then $B$ must be True. ^rule-modus-ponens
- ⤷ **Non Sequitur ("It Does Not Follow")**: A fallacy where the conclusion does not logically follow from the premises, even if the premises themselves are true. ^def-non-sequitur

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

### 🔹 Operator Precedence, Semantic Classifications & Quine's Method

- ⤷ **Order of Operations (Highest to Lowest)**: ^rule-operator-precedence
  $$\neg \quad , \quad \wedge \quad , \quad \vee \quad , \quad \rightarrow \quad , \quad \leftrightarrow$$
  - ↳ **Associativity** *(Ebook §6.2)*: When $\wedge$, $\vee$, or $\rightarrow$ appear in succession without parentheses, evaluate **left to right** (e.g., $A \rightarrow B \rightarrow C$ means $(A \rightarrow B) \rightarrow C$).

> [!tip] 💡 Recall Hack — Precedence Mnemonic
> **N**ever **A**rgue **O**ver **I**mplied **B**iconditionals ($\neg , \wedge , \vee , \rightarrow , \leftrightarrow$).

- ⤷ **Truth Table Semantic Classifications**:
  - ↳ **Tautology**: A [[#^def-wff|WFF]] whose final column is ==100% True== across every single row (e.g., $P \vee \neg P$). ^def-tautology
  - ↳ **Contradiction**: A [[#^def-wff|WFF]] whose final column is ==100% False== across every single row (e.g., $P \wedge \neg P$). ^def-contradiction
  - ↳ **Contingency**: A [[#^def-wff|WFF]] whose final column contains a ==mix of True and False== rows (e.g., $\neg P \rightarrow Q \wedge R$ evaluates to 5 True rows and 3 False rows). ^def-contingency
- ⤷ **Quine's Method** *(Ebook §6.2)*: A fast alternative to building massive $2^n$ truth tables. Pick a variable $A$ in $W$, evaluate $W(A/T)$ and $W(A/F)$ by simplifying with basic laws, and branch like a binary tree: ^method-quine
  - ↳ All leaves simplify to $T$ $\implies$ **[[#^def-tautology|Tautology]]**.
  - ↳ All leaves simplify to $F$ $\implies$ **[[#^def-contradiction|Contradiction]]**.
  - ↳ Mix of $T$ and $F$ leaves $\implies$ **[[#^def-contingency|Contingency]]**.

#### 🔢 High-Yield Logical Equivalences (Must-Memorise)

- ⤷ **De Morgan's Laws**: $\neg(A \wedge B) \equiv \neg A \vee \neg B$ and $\neg(A \vee B) \equiv \neg A \wedge \neg B$ — ==distributing negation across parentheses flips `AND` into `OR` and `OR` into `AND`==. ^rule-de-morgan
- ⤷ **Distributive Laws**: $A \wedge (B \vee C) \equiv (A \wedge B) \vee (A \wedge C)$ and $A \vee (B \wedge C) \equiv (A \vee B) \wedge (A \vee C)$. ^rule-distributive
- ⤷ **Negation of a Conditional**: $\neg(A \rightarrow B) \equiv A \wedge \neg B$ — ==negating an If–Then yields an `AND` statement==, never another If–Then. ^rule-negate-conditional
- ⤷ **Quantifier Negation**: $\neg(\text{Every } x \text{ is } P) \equiv \text{Some } x \text{ is not } P$; $\neg(\text{Some } x \text{ is } P) \equiv \text{Every } x \text{ is not } P$. ^rule-quantifier-negation
- ⤷ **Proof-Helper Conditional Equivalences** *(Ebook §1.1)*: ^rule-proof-equivalences
  - ↳ **Disjunctive Antecedent**: $(A \vee B) \rightarrow C \equiv (A \rightarrow C) \wedge (B \rightarrow C)$
  - ↳ **Disjunctive Consequent**: $A \rightarrow (B \vee C) \equiv (A \wedge \neg B) \rightarrow C$
  - ↳ **Exportation / Importation**: $(A \wedge B) \rightarrow C \equiv A \rightarrow (B \rightarrow C)$

---

## 🔌 3. Boolean Algebra, Normal Forms & Digital Logic Gates

- ⤷ **Boolean Algebra**: The branch of algebra $\langle B; +, \cdot, \overline{\phantom{x}}, 0, 1 \rangle$ where variables take binary [[#^def-truth-value|truth values]] ($1 = \text{True}$, $0 = \text{False}$), using $+$ for `OR`, $\cdot$ for `AND`, and an overbar ($\overline{x}$) for `NOT`. ^def-boolean-algebra
- ⤷ **Duality Principle** *(Ebook §9.2)*: Whenever a Boolean identity is true, its **dual**—obtained by simultaneously swapping $+\leftrightarrow \cdot$ and $0 \leftrightarrow 1$—is also guaranteed to be true. ^rule-duality
- ⤷ **Physical Voltage Mapping**: Digital circuits execute [[#^def-boolean-algebra|Boolean algebra]] physically using ==High Voltage ($1 = \text{True}$)== and ==Low Voltage ($0 = \text{False}$)==.
- ⤷ **Logic Gate**: An elementary physical circuit component that executes a basic Boolean operation on one or more binary voltage signals: ^def-logic-gate
  - ↳ **AND Gate ($x \cdot y$)**: Outputs $1$ only when both inputs are $1$.
  - ↳ **OR Gate ($x + y$)**: Outputs $1$ if at least one input is $1$.
  - ↳ **NOT Gate ($\overline{x}$)**: Inverts a single binary signal ($0 \leftrightarrow 1$).
- ⤷ **Adequate (Functionally Complete) Sets of Connectives** *(Ebook §6.2)*: A set of connectives/gates capable of expressing **every** possible truth function. Examples include: ^def-functional-completeness
  - ↳ **3-element**: $\{\text{AND, OR, NOT}\}$
  - ↳ **2-element**: $\{\neg, \vee\}$, $\{\neg, \wedge\}$, $\{\neg, \rightarrow\}$
  - ↳ **1-element (Universal Gates)**: ==$\{\text{NAND}\}$ alone== or ==$\{\text{NOR}\}$ alone==.
- ⤷ **Circuit Simplification**: Applying Boolean algebra identities ==minimises hardware gate count, physical cost, and signal propagation delay==.

> [!tip] 💡 Intuition & Recall Hack — Spotting Gate Shapes
> - **AND** ends with the letter **D** $\rightarrow$ the gate has a flat back and a rounded **D**-shape.
> - **OR** curves inward at the back like a rocket nosecone.
> - **NOT** is a triangle with a tiny **inverter bubble** at its tip (the bubble is what performs the flip).

### 🔹 Worked Hardware Examples: Half-Adder & Full Adder

- ⤷ **Simplified Half-Adder**: Adds two single binary digits $x$ and $y$ to produce a `summand` (sum) bit and a `carry` bit, optimised to use ==4 gates instead of 6==.
  - ↳ $\text{carry}(x, y) = x \cdot y$
  - ↳ $\text{summand}(x, y) = (x + y) \cdot \overline{(x \cdot y)}$

> [!bug] 🚨 Lecture Material Discrepancy
> In the Half-Adder truth table on the lecture slide, rows 2 and 3 both mistakenly print `0 0 1 | 1`. The mathematically correct 4-row table is shown below:

| $x$ | $y$ | $\text{carry}$ ($x \cdot y$) | $\text{summand}$ |
| :-: | :-: | :-: | :-: |
| $0$ | $0$ | $0$ | $0$ |
| $0$ | $1$ | $0$ | $1$ |
| $1$ | $0$ | $0$ | $1$ |
| $1$ | $1$ | $1$ | $0$ |

^ref-half-adder

- ⤷ **Full Adder** *(Ebook §9.2)*: Adds **three** binary digits ($x$, $y$, and a carry-in $z$ from a previous column) by chaining two Half-Adders and one OR gate: ^def-full-adder
  - ↳ $\text{sum}(x, y, z) = \overline{x}(\overline{y}z + y\overline{z}) + x(\overline{y}\overline{z} + yz)$
  - ↳ $\text{carry}(x, y, z) = yz + x(\overline{y}z + y\overline{z})$

### 🔹 Normal Forms (DNF & CNF) & Boolean Simplification Laws

- ⤷ **Literal** *(Ebook §6.2)*: A single propositional variable or its negation (e.g., $P$ or $\neg P$). ^def-literal
- ⤷ **Minterm (Fundamental Conjunction)**: An `AND` bundle ($\wedge$ or $\cdot$) containing every input variable in a single truth-table row—written **plain** ($P$) if $T$/$1$ and **negated** ($\neg P$ or $\overline{P}$) if $F$/$0$—acting as a ==strict checklist matching only that specific row==. ^def-minterm
- ⤷ **Full Disjunctive Normal Form (Full DNF)**: A canonical Boolean formula written as an ==`OR` ($\vee$) list of [[#^def-minterm|minterms]]== for every row where the function outputs $T$ ($1$). ^def-full-dnf
- ⤷ **3-Second Full DNF Recipe**: Circle every $T$ ($1$) row in the output column (ignore $F$/$0$ rows); for each circled row, write a [[#^def-minterm|minterm]] (`AND` bundle: plain if $T$, negated if $F$), then ==join all bundles with $\vee$==. ^method-full-dnf
- ⤷ **Full Conjunctive Normal Form (Full CNF)** *(Ebook §6.2)*: The dual of Full DNF—an `AND` ($\wedge$) list of `OR` bundles (maxterms) built from every row where the function outputs ==$F$ ($0$)==, using **plain** ($P$) if $F$ and **negated** ($\neg P$) if $T$. ^def-full-cnf
  - ↳ *Algebraic Trick to Add Missing Variables*: Multiply a DNF term by $(R \vee \neg R) \equiv T$, or add $(R \wedge \neg R) \equiv F$ to a CNF term, then distribute.

#### 🔢 Boolean Simplification Toolkit

- ⤷ **Absorption Laws (#1 Simplification Weapon)**: ^rule-absorption
  - ↳ *Standard*: $x + (x \cdot y) = x$ and $x \cdot (x + y) = x$ — deletes a paired term whenever ==one lone variable matches the same variable inside parentheses== with the opposite operator.
  - ↳ *Extended (Ebook §9.2)*: $x + \overline{x}y = x + y$ and $x(\overline{x} + y) = xy$ — the negated twin inside gets absorbed away.
- ⤷ **Identity Laws**: $x + 0 = x$ and $x \cdot 1 = x$ — passes $x$ through unchanged. ^rule-identity
- ⤷ **Domination (Zero/One) Laws**: $x + 1 = 1$ and $x \cdot 0 = 0$ — locks the output permanently. ^rule-domination
- ⤷ **Idempotent Laws**: $x + x = x$ and $x \cdot x = x$ — duplicate signals collapse to one. ^rule-idempotent
- ⤷ **Complement Laws**: $x + \overline{x} = 1$ and $x \cdot \overline{x} = 0$. ^rule-complement
- ⤷ **Involution (Double Negation) Law** *(Ebook §9.2)*: $\overline{\overline{x}} = x$. ^rule-involution

---

## ⚖️ 4. Informal Proof Techniques & Number Theory Toolkit *(Ebook §1.1)*

> [!important] 🎯 Why This Section Matters
> Your Lesson 1 PPT omitted formal proof methods, even though they are heavily tested in quizzes and exams. Everything below comes directly from **Hein §1.1 ("A Proof Primer")**.

### 🔹 Number Theory Definitions ("Something to Talk About")

- ⤷ **Even Integer**: An integer $x$ is even iff $x = 2k$ for some integer $k$. ^def-even
- ⤷ **Odd Integer**: An integer $x$ is odd iff $x = 2k + 1$ for some integer $k$. *(Every integer is strictly even or odd, never both.)* ^def-odd
- ⤷ **Divisibility ($d \mid n$)**: An integer $d$ divides $n$ ($d$ is a divisor of $n$) iff $d \ne 0$ and $n = dk$ for some integer $k$. ^def-divides
  - ↳ *Property 1.1.1a (Transitivity)*: If $d \mid a$ and $a \mid b$, then $d \mid b$.
  - ↳ *Property 1.1.1b (Linear Combination)*: If $d \mid a$ and $d \mid b$, then $d \mid (ax + by)$ for any integers $x, y$.
- ⤷ **Prime Number**: An integer $p > 1$ whose only positive divisors are $1$ and $p$ (e.g., $2, 3, 5, 7, 11, 13, \dots$). ^def-prime

### 🔹 Master Proof Techniques Reference

| Proof Method | Starting Move | Goal / Stopping Condition | Best Used When... |
| :--- | :--- | :--- | :--- |
| **Exhaustive Checking** | List every single case in a finite set. | Verify the property holds for **all** cases. | The domain is small and finite (e.g., $2 \le n \le 7$). |
| **Counterexample** | Find **one** specific instance that breaks the claim. | Show antecedent is $T$ and consequent is $F$. | **Disproving** a universal ("for all") claim. |
| **Direct (Conditional) Proof** | Assume antecedent $A$ is **True**. | Deduce consequent $B$ step-by-step. | $A \rightarrow B$ has a clean algebraic path forward. |
| **Proof by Contrapositive** | Assume $\neg B$ is **True**. | Deduce $\neg A$ step-by-step. | Starting from $A$ is awkward, but $\neg B$ is easy. |
| **Proof by Contradiction** | Assume the proposition $P$ is **False** ($\neg P$). | Reach an impossible clash (e.g., $1 = 0$, even = odd). | Proving "not" statements (e.g., $x \nmid y$) or uniqueness. |
| **Minimal Counterexample** | Assume false; pick the **smallest** failing case. | Construct an even smaller failing case (contradiction). | Proving properties for all integers $n > 1$. |
| **If and Only If (`iff`)** | Split $A \leftrightarrow B$ into two directions. | Prove $A \rightarrow B$ **and** $B \rightarrow A$ (or chain `iff`s). | Proving two conditions are logically identical. |
| **Constructive Existence** | Build or name a concrete object $x$. | Show $x$ satisfies the required property. | Proving "there exists..." (preferred in CS). |
| **Mathematical Induction** *(Preview §4.4)* | Prove base case $P(m)$ is True. | Assume $P(k)$ is True, then prove $P(k+1)$ is True. | Proving a claim holds for **all integers** $n \ge m$. |

^ref-proof-methods

### 🔹 Deep Dive: Proof Patterns & Traps

- ⤷ **Proof by Cases**: Split an arbitrary integer into exhaustive cases (e.g., Case 1: $x$ is even; Case 2: $x$ is odd) and prove the conclusion holds in every case.
- ⤷ **Handling Disjunctions in Proofs**:
  - ↳ To prove $(A \vee B) \rightarrow C$: Prove **both** $A \rightarrow C$ and $B \rightarrow C$.
  - ↳ To prove $A \vee B$: Assume $\neg A$ and prove $B$ (or assume $\neg B$ and prove $A$).
  - ↳ To prove $A \rightarrow (B \vee C)$: Assume $A$ and $\neg B$, then prove $C$.
- ⤷ **Proof by Contradiction (*Reductio ad Absurdum*)**:
  - ↳ *Mental Model*: A contradiction always **destroys its own starting assumption**. To prove $P$ is True, you must feed $\neg P$ (assume $P$ is False) into the logic machine so the crash destroys $\neg P$, leaving $P$ standing as True.
  - ↳ *Negating a Conditional*: To prove $A \rightarrow B$ by contradiction, assume ==$A$ is True AND $B$ is False== ($A \wedge \neg B$), then derive a contradiction.
- ⤷ **What Is NOT a Valid Proof?**:
  - ↳ Checking one or two examples to prove an infinite "for all" statement.
  - ↳ Any method involving **guessing** or assuming the conclusion you are trying to prove.

### 🔹 Worked Textbook Proof Examples *(Ebook §1.1)*

> [!example] 🧪 Textbook Example A — Direct Proof (Even Sum)
> Prove: *"If $x$ and $y$ are odd integers, then $x + y$ is even."*

> [!check]- ✅ Reveal Proof
> Assume $x$ and $y$ are odd. By definition ([[#^def-odd|Odd Integer]]), $x = 2k + 1$ and $y = 2m + 1$ for some integers $k, m$. Then:
> $$x + y = (2k + 1) + (2m + 1) = 2k + 2m + 2 = 2(k + m + 1)$$
> Since $k + m + 1$ is an integer, $x + y$ has the form $2n$, so $x + y$ is even. **QED.**

> [!example] 🧪 Textbook Example B — Proof by Contrapositive
> Prove: *"If $xy$ is odd, then $x$ is odd and $y$ is odd."*

> [!check]- ✅ Reveal Proof
> Instead of starting with $xy = 2k + 1$ (hard to factor), prove the [[#^def-contrapositive|contrapositive]]: *"If $x$ is even or $y$ is even, then $xy$ is even."*
> - **Case 1**: Assume $x$ is even ($x = 2k$). Then $xy = (2k)y = 2(ky)$, which is even.
> - **Case 2**: Assume $y$ is even ($y = 2m$). Then $xy = x(2m) = 2(xm)$, which is even.
> Since the contrapositive is true, the original statement is true. **QED.**

> [!example] 🧪 Textbook Example C — Proof by Contradiction
> Prove: *"If $n$ is an integer, then $n^2 + 2$ is not divisible by $4$."*

> [!check]- ✅ Reveal Proof
> Assume the statement is **False**: let $n$ be an integer such that $4 \mid (n^2 + 2)$, meaning $n^2 + 2 = 4k$ for some integer $k$.
> - **Case 1 ($n$ is even, $n = 2m$)**: $4k = (2m)^2 + 2 = 4m^2 + 2$. Dividing by $2$ gives $2k = 2m^2 + 1$ (an even number equals an odd number — **contradiction**).
> - **Case 2 ($n$ is odd, $n = 2m + 1$)**: $4k = (2m + 1)^2 + 2 = 4m^2 + 4m + 3 \implies 4k - 4m^2 - 4m = 3$ (an even number equals $3$ — **contradiction**).
> Since $n$ can be neither even nor odd, our assumption is impossible. Thus $4 \nmid (n^2 + 2)$. **QED.**

> [!example] 🧪 Textbook Example D — Minimal Counterexample
> Prove: *"Every integer $n > 1$ is divisible by a prime."*

> [!check]- ✅ Reveal Proof
> Assume the statement is **False**. Then some integer $n > 1$ is not divisible by any prime. Since a prime divides itself, $n$ cannot be prime, so $n$ has at least one divisor $d$ with $1 < d < n$. Let $d$ be the **smallest** such divisor of $n$.
> Now $d$ cannot be prime (otherwise $d$ would be a prime divisor of $n$). Thus $d$ has a divisor $a$ with $1 < a < d$. Since $a \mid d$ and $d \mid n$, transitivity (Property 1.1.1a) gives $a \mid n$ with $1 < a < d$—contradicting that $d$ was the smallest divisor of $n$ greater than $1$. **QED.**

---

## ✍️ 5. Practice Problems: Boardworks 1 to 10 (From Lecture PPT)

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
> 1. **"If $x > 0$ and $y > 0$, then $x + y > 0$."**
>    - ↳ **[[#^def-converse|Converse]]**: *"If $x + y > 0$, then $x > 0$ and $y > 0$."* $\rightarrow$ **False** (Counterexample: $x = 5, y = -2$).
>    - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x + y \le 0$, then $x \le 0$ or $y \le 0$."*
> 2. **"If $x$ divides $y$, then $x$ divides $3y$."**
>    - ↳ **[[#^def-converse|Converse]]**: *"If $x$ divides $3y$, then $x$ divides $y$."* $\rightarrow$ **False** (Counterexample: $x = 3, y = 2 \implies 3 \mid 6$, yet $3 \nmid 2$).
>    - ↳ **[[#^def-contrapositive|Contrapositive]]**: *"If $x$ does not divide $3y$, then $x$ does not divide $y$."*
> 3. **"If $x$ is even, then $x + 1$ is odd and $x + 2$ is even."**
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
# 🏛️ Discrete Structures [CO1] — Lesson 2: Set Theory, Matrices, & AI Applications

## 📦 1. Foundations & Set Notation

> [!bug] 🚨 Lecture Material Discrepancy
> 
> Several slides in the lecture deck drop Unicode mathematical symbols during export (rendering `b V` instead of $b \notin V$, `( )` instead of $\emptyset$, and `A B` instead of $A \cap B$), and Boardwork 3 writes symmetric difference as $A + B$ rather than the standard $A \oplus B$. Use standard symbols ($\notin, \emptyset, \cap, \oplus$) in written proofs and exams unless an instructor explicitly specifies otherwise.
> 
>   

- ⤷ **Set**: A ==well-defined collection of distinct, unordered objects== where duplicates and sequence carry no significance. ^def-set
    
    - ↳ **Element (Member)**: An individual object belonging to a set, denoted $x \in A$ ("$x$ is an element of $A$") or $x \notin A$ ("$x$ is not an element of $A$").
        
    - ↳ **Singleton Set**: A set containing ==exactly one element==, such as $\{a\}$ or $\{\emptyset\}$.
        
    - ↳ **Set Equality ($A = B$)**: Two sets are equal if and only if they contain ==the exact same distinct elements== ($A \subseteq B$ and $B \subseteq A$), regardless of listing order or repetition.
        
    
    > → _Example_: $\{1, 2, 3\} = \{3, 1, 2\} = \{1, 2, 2, 3\}$ all represent the exact same set of three elements.
    

📊 `set`: _an unordered bag of unique items where only membership—never order or duplicates—matters_

  

## ✍️ Methods of Representing Sets

|**Representation Form**|**Formal Structure**|**Worked Example**|**Best Used When**|
|---|---|---|---|
|**Roster (Listing) Form**|Lists every distinct element explicitly inside curly braces $\{ \dots \}$|$V = \{a, e, i, o, u\}$|The set is ==small and finite==.|
|**Set-Builder Form**|Specifies a ==defining rule or predicate== $P(x)$ that elements must satisfy: $\{x \mid P(x)\}$|$E = \{x \mid x \text{ is an even integer}\}$|The set is ==large, infinite, or pattern-driven==.|

## 🌐 Special & Standard Number Sets

- ⤷ **Empty Set (Null Set)**: The unique set containing ==zero elements==, denoted $\emptyset$ or $\{\}$. ^def-empty-set
    
- ⤷ **Universal Set ($U$)**: The overarching domain containing ==every object under consideration== for a given problem. ^def-universal-set
    
- ⤷ **Standard Number Domains**:
    
    - ↳ **Natural Numbers ($\mathbb{N}$)**: $\{0, 1, 2, 3, \dots\}$ _(in discrete mathematics and computer science, $0$ is included in $\mathbb{N}$)_.
        
    - ↳ **Integers ($\mathbb{Z}$)**: $\{\dots, -2, -1, 0, 1, 2, \dots\}$.
        
    - ↳ **Rational Numbers ($\mathbb{Q}$)**: All fractions $\frac{p}{q}$ where $p, q \in \mathbb{Z}$ and $q \neq 0$.
        
    - ↳ **Real Numbers ($\mathbb{R}$)**: All rational and irrational numbers along the continuous number line.
        

> [!warning] ⚠️ Exam Trap: $\emptyset$ vs. $\{\emptyset\}$
> 
> The empty set $\emptyset$ has **$0$ elements** (an empty box). By contrast, $\{\emptyset\}$ is a singleton set containing **$1$ element** (a box holding an empty box inside it). Never treat them as identical.
> 
>   

> [!info] 📖 Textbook Note: Why "Well-Defined" Matters (Russell's Paradox & Multisets)
> 
>   
> 
> - **Russell's Paradox**: Unrestricted self-reference—such as defining $T = \{A \mid A \notin A\}$ (the set of all sets that do not contain themselves)—creates a logical contradiction ($T \in T \iff T \notin T$). Requiring sets to be _well-defined_ prevents paradoxes.
>     
> - **Bags (Multisets)**: Unlike standard sets, a **bag** (denoted with square brackets, e.g., $[2, 2, 3]$) ==permits repeated elements== while still ignoring order, making it useful for prime factorisations such as $p(12) = [2, 2, 3]$.
>     

#### 🪆 2. Subsets & Power Sets

- ⤷ **Subset ($A \subseteq B$)**: Set $A$ is a subset of $B$ if ==every single element in $A$ is also inside $B$== ($\forall x (x \in A \rightarrow x \in B)$). ^def-subset
    
    - ↳ **Universal Empty Subset Axiom**: The [[#^def-empty-set|empty set]] is vacuously a subset of every set ($\emptyset \subseteq A$), because there is no element inside $\emptyset$ that could possibly violate the condition.
        
    - ↳ **Reflexive Subset Property**: Every set is a subset of itself ($A \subseteq A$).
        
    - ↳ **Double-Inclusion Proof Strategy**: To prove two sets are equal ($A = B$), prove both $A \subseteq B$ and $B \subseteq A$.
        
- ⤷ **Proper Subset ($A \subset B$)**: Set $A$ is a subset of $B$, AND ==$B$ contains at least one extra element== not found in $A$ ($A \subseteq B$ and $A \neq B$). ^def-proper-subset
    



- ⤷ **Power Set ($\mathcal{P}(A)$)**: The ==collection of all possible subsets== of set $A$. ^def-power-set
    

$$\lvert \mathcal{P}(A) \rvert = 2^n \qquad \text{and} \qquad \text{Proper Subsets} = 2^n - 1$$

^formula-powerset

  

> → _Example_: Given $A = \{1, 2\}$ ($n = 2$), its power set contains $2^2 = 4$ subsets: $\mathcal{P}(A) = \{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$. Subtracting $A$ itself leaves $2^2 - 1 = 3$ proper subsets.
> 
>   

> [!tip] 💡 Intuition: The Binary Light-Switch Model
> 
> To build a subset of an $n$-element set, walk down the list of items and flip a switch for each: **Include ($1$)** or **Exclude ($0$)**. With $2$ choices per item across $n$ items, there are $2 \times 2 \times \dots \times 2 = 2^n$ possible subsets.
> 
>   

#### ⚙️ 3. Set Operations & Laws

Let $U = \{1, 2, 3, 4, 5, 6, 7\}$, $A = \{1, 2, 3, 4\}$, and $B = \{3, 4, 5, 6\}$.

  

|**Operation**|**Symbol**|**Formal Definition**|**Worked Result (A,B above)**|**Logic Bridge**|
|---|---|---|---|---|
|**Union**|$A \cup B$|$\{x \mid x \in A \text{ or } x \in B\}$ (all items combined)|$\{1, 2, 3, 4, 5, 6\}$|Inclusive **OR** ($\vee$)|
|**Intersection**|$A \cap B$|$\{x \mid x \in A \text{ and } x \in B\}$ (shared overlap only)|$\{3, 4\}$|Strict **AND** ($\wedge$)|
|**Difference**|$A - B$|$\{x \mid x \in A \text{ and } x \notin B\}$ ($A$ without $B$)|$\{1, 2\}$ _(while $B - A = \{5, 6\}$)_|$A \wedge \neg B$|
|**Complement**|$A'$ or $\overline{A}$|$\{x \in U \mid x \notin A\}$ (everything outside $A$)|$\{5, 6, 7\}$|Negation **NOT** ($\neg$)|
|**Symmetric Difference**|$A \oplus B$|$(A - B) \cup (B - A)$ (in one set only, not both)|$\{1, 2, 5, 6\}$|Exclusive **XOR** ($\oplus$)|

- ⤷ **Union ($A \cup B$)**: Combines every distinct element belonging to ==either $A$, $B$, or both==. ^def-union
    
- ⤷ **Intersection ($A \cap B$)**: Extracts only the elements ==shared simultaneously by both $A$ and $B$==. ^def-intersection
    
- ⤷ **Disjoint Sets**: Two sets with ==zero elements in common== ($A \cap B = \emptyset$). ^def-disjoint
    

> [!info] 📖 Fundamental Set Identities (Boolean Algebra Bridge)
> 
> Set operations obey the exact same algebraic laws as propositional logic (replacing $\cup \leftrightarrow \vee$, $\cap \leftrightarrow \wedge$, $' \leftrightarrow \neg$, $U \leftrightarrow \mathbf{T}$, and $\emptyset \leftrightarrow \mathbf{F}$):
> 
>   
> 
> - **Identity Laws**: $A \cup \emptyset = A$ and $A \cap U = A$
>     
> - **Domination Laws**: $A \cup U = U$ and $A \cap \emptyset = \emptyset$
>     
> - **Idempotent & Double Complement**: $A \cup A = A$, $A \cap A = A$, and $(A')' = A$
>     
> - **Absorption Laws**: $A \cap (A \cup B) = A$ and $A \cup (A \cap B) = A$
>     
> - **Distributive Laws**: $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ and $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$
>     
> - **De Morgan's Laws**: $(A \cup B)' = A' \cap B'$ and $(A \cap B)' = A' \cup B'$
>     

#### 🔢 4. Cardinality & Counting Principles

- ⤷ **Cardinality ($\lvert S \rvert$)**: The ==number of distinct elements== inside a finite set $S$. ^def-cardinality
    
- ⤷ **Principle of Inclusion-Exclusion (PIE)**: Prevents ==double-counting overlapping elements== when merging sets.
    

$$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$$

^formula-pie-2

  

$$\lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert$$

^formula-pie-3

  

- ⤷ **Minimum Overlap Inequality**: Because $\lvert A \cup B \rvert \le \lvert U \rvert$, rearranging PIE yields a lower bound on shared elements: $\lvert A \cap B \rvert \ge \lvert A \rvert + \lvert B \rvert - \lvert U \rvert$.
    
- ⤷ **Set Difference Cardinality Rule**: Counts elements exclusive to $A$ by subtracting the overlap:
    

$$\lvert A - B \rvert = \lvert A \rvert - \lvert A \cap B \rvert$$

^formula-diff-card

  

- ⤷ **Infinite Set Cardinalities**:
    
    - ↳ **Countably Infinite**: Sets such as $\mathbb{N}$, $\mathbb{Z}$, and $\mathbb{Q}$ whose elements ==can be listed one-by-one== in a bijection with $\mathbb{N}$.
        
    - ↳ **Uncountably Infinite**: Sets such as $\mathbb{R}$ and $\mathcal{P}(\mathbb{N})$ that are ==too dense to list one-by-one== (proven via Cantor's diagonalisation).
        

> [!example] 🧪 Worked Example: Club Survey
> 
> In a class, $18$ students play Basketball ($\lvert B \rvert = 18$), $14$ play Volleyball ($\lvert V \rvert = 14$), and $5$ play both ($\lvert B \cap V \rvert = 5$).
> 
>   
> 
> - **Total playing either sport**: $\lvert B \cup V \rvert = 18 + 14 - 5 = \mathbf{27}$
>     
> - **Basketball only**: $\lvert B - V \rvert = 18 - 5 = \mathbf{13}$
>     

#### 🧮 5. Matrices & Boolean Set-Membership Tables

- ⤷ **Matrix**: A ==rectangular grid of numbers== arranged in $m$ horizontal rows and $n$ vertical columns (an $m \times n$ matrix). ^def-matrix
    
    - ↳ **Matrix Addition ($A + B$)**: Add corresponding entries at identical $(i, j)$ positions; ==requires identical dimensions== ($m \times n$).
        
    - ↳ **Matrix Multiplication ($AB$)**: Defined only when inner dimensions match ($A_{m \times k} \cdot B_{k \times n} = C_{m \times n}$). Each entry $c_{ij}$ is the ==dot product of Row $i$ of $A$ with Column $j$ of $B$==.
        

> [!warning] ⚠️ Exam Trap: Non-Commutativity of Matrices
> 
> Unlike standard numbers, matrix multiplication is **not commutative**: in general, **$AB \neq BA$**. Always preserve left-to-right multiplication order.
> 
>   

> [!example] 🧪 Worked Example: $2 \times 2$ Matrix Multiplication
> 
> Given $A = \begin{bmatrix} 2 & 3 \\ 1 & 4 \end{bmatrix}$ and $B = \begin{bmatrix} 5 & 1 \\ 2 & 6 \end{bmatrix}$:
> 
>   
> 
> - $\text{Row 1, Col 1} = 2(5) + 3(2) = 16$ | $\text{Row 1, Col 2} = 2(1) + 3(6) = 20$
>     
> - $\text{Row 2, Col 1} = 1(5) + 4(2) = 13$ | $\text{Row 2, Col 2} = 1(1) + 4(6) = 25$
>     
> 
> $$AB = \begin{bmatrix} 16 & 20 \\ 13 & 25 \end{bmatrix}$$

- ⤷ **Zero-One (Boolean) Set-Membership Matrix**: Represents subsets over a finite [[#^def-universal-set|universe]] $U$ by placing **$1$** if an element belongs to the set and **$0$** if it does not. ^def-boolean-matrix
    
    - ↳ **Union via Bitwise OR ($\vee$)**: Apply logical OR entry-by-entry across rows ($1 \vee 0 = 1$).
        
    - ↳ **Intersection via Bitwise AND ($\wedge$)**: Apply logical AND entry-by-entry across rows ($1 \wedge 0 = 0$).
        

#### 🚀 6. Computing, Databases, & AI/ML Applications

##### 💻 Practical Software & Systems Engineering

- ⤷ **Relational Databases & SQL**: Database tables act as sets of records; SQL `UNION`, `INTERSECT`, and `EXCEPT` execute [[#^def-union|$\cup$]], [[#^def-intersection|$\cap$]], and $-$ directly on query result sets.
    
- ⤷ **Search Engines**: Searching `"cats AND dogs"` retrieves the [[#^def-intersection|intersection]] ($C \cap D$) of inverted-index document sets matching each keyword.
    
- ⤷ **Access Control & App Permissions**: Role-based permissions merge allowed privileges via **union** ($\cup$) and strip restricted actions via **set difference** ($-$).
    

##### 🤖 Artificial Intelligence & Machine Learning

- ⤷ **Disjoint Train/Test Splits**: Training data ($D_{\text{train}}$) and evaluation data ($D_{\text{test}}$) must be strictly [[#^def-disjoint|disjoint]] ($D_{\text{train}} \cap D_{\text{test}} = \emptyset$) to ==prevent data leakage== and ensure the model generalises rather than memorises answers.
    
- ⤷ **Recommendation Systems (Jaccard Similarity)**: Measures preference overlap between two users' item sets $A$ and $B$ on a $0$ to $1$ scale:
    

$$J(A, B) = \frac{\lvert A \cap B \rvert}{\lvert A \cup B \rvert}$$

^formula-jaccard

  

> → _Example_: If User $A = \{\text{Inception, Avatar, Matrix, Dune}\}$ and User $B = \{\text{Avatar, Dune, Interstellar, Tenet}\}$, then $\lvert A \cap B \rvert = 2$ and $\lvert A \cup B \rvert = 6$, giving $J(A, B) = \frac{2}{6} = \frac{1}{3} \approx 33.3\%$.
> 
>   

- ⤷ **Computer Vision — Intersection over Union (IoU)**: Evaluates object-detection bounding boxes by dividing the overlapping area of the ground-truth box ($A$) and predicted box ($P$) by their combined area:
    

$$\text{IoU} = \frac{\lvert A \cap P \rvert}{\lvert A \cup P \rvert}$$

^formula-iou

  

- ⤷ **AI Classifier Evaluation (Confusion Matrix Set Regions)**: Every prediction made by a binary classifier (such as a spam filter comparing Actual Spam $A$ against AI Predicted Spam $P$) lands in one of four mutually exclusive set regions:
    

|**Metric**|**Set Region**|**Plain-English Meaning**|
|---|---|---|
|**True Positives (TP)**|$A \cap P$|Actual spam ==correctly caught== by the filter.|
|**False Negatives (FN)**|$A - P$|Actual spam ==missed== by the filter (Type II error).|
|**False Positives (FP)**|$P - A$|Legitimate emails ==wrongly flagged== as spam (Type I error).|
|**True Negatives (TN)**|$(A \cup P)'$|Legitimate emails ==safely delivered== to the inbox.|

#### ✍️ 7. Worked Boardwork & Seatwork Compendium (1–12)

> [!example] 📝 Boardwork 1: Translate Between Roster & Set-Builder Forms
> 
> **Part A — Write in Roster (List) Form:**
> 
>   
> 
> - $A = \{x \mid x \text{ is a positive integer less than } 7\}$
>     
> - $B = \{x \mid x \text{ is a distinct letter in "MATHEMATICS"}\}$
>     
> - $C = \{x \mid x \text{ is a positive factor of } 18\}$
>     
> 
> **Part B — Write in Set-Builder Form:**
> 
>   
> 
> - $D = \{2, 4, 6, 8, 10\}$
>     
> - $E = \{1, 4, 9, 16, 25, 36\}$
>     
> - $F = \{5, 10, 15, 20, 25, \dots\}$
>     

> [!check]- ✅ Answer & Solution (Boardwork 1)
> 
> **Part A (Roster Form):**
> 
>   
> 
> - $A = \{1, 2, 3, 4, 5, 6\}$ _(Note: $0$ is neither positive nor negative, so positive integers begin at $1$.)_
>     
> - $B = \{\text{M}, \text{A}, \text{T}, \text{H}, \text{E}, \text{I}, \text{C}, \text{S}\}$ _(Duplicates $\text{M}, \text{A}, \text{T}$ are listed only once; $8$ distinct letters total.)_
>     
> - $C = \{1, 2, 3, 6, 9, 18\}$
>     
> 
> **Part B (Set-Builder Form):**
> 
>   
> 
> - $D = \{x \mid x \text{ is a positive even integer } \le 10\}$ _(or $\{2k \mid k \in \mathbb{Z}, 1 \le k \le 5\}$)_
>     
> - $E = \{x \mid x = n^2 \text{ for } n \in \mathbb{Z}, 1 \le n \le 6\}$
>     
> - $F = \{x \mid x = 5k \text{ for } k \in \mathbb{Z}^+\}$ _(all positive multiples of $5$)_
>     

> [!example] 📝 Boardwork 2: Check Membership, Subsets & Power Sets
> 
>   
> 
> 1. **True or False?** Let $S = \{2, 4, 6\}$. Decide if each statement is True or False:
>     
>     - $2 \in S$
>         
>     - $\{2\} \in S$
>         
>     - $\{2, 6\} \subseteq S$
>         
>     - $\emptyset \subseteq S$
>         
> 2. **List All Subsets:** Write out the complete [[#^def-power-set|power set]] of $T = \{x, y, z\}$ and verify the count using $2^n$.
>     
> 3. **Proper Subsets:** How many [[#^def-proper-subset|proper subsets]] does a set with $5$ elements have? Explain why.
>     

> [!check]- ✅ Answer & Solution (Boardwork 2)
> 
>   
> 
> 4. **Membership & Subset Checks ($S = \{2, 4, 6\}$):**
>     
>     - $2 \in S \rightarrow$ **True** ($2$ is an element inside $S$).
>         
>     - $\{2\} \in S \rightarrow$ **False** ($\{2\}$ is a _set_, not a raw number inside $S$; $\{2\} \subseteq S$ is true, whereas $\{2\} \in \mathcal{P}(S)$).
>         
>     - $\{2, 6\} \subseteq S \rightarrow$ **True** (every element in $\{2, 6\}$ belongs to $S$).
>         
>     - $\emptyset \subseteq S \rightarrow$ **True** (the empty set is a subset of every set).
>         
> 5. **Power Set of $T = \{x, y, z\}$ ($n = 3$):**
>     
> 
> $$\mathcal{P}(T) = \{\emptyset, \{x\}, \{y\}, \{z\}, \{x, y\}, \{x, z\}, \{y, z\}, \{x, y, z\}\}$$
> 
> - **Verification**: $2^3 = \mathbf{8}$ subsets total.
>     
> 
> 3. **Proper Subsets for $n = 5$:**
>     
>     - Using [[#^formula-powerset|$2^n - 1$]]: $2^5 - 1 = 32 - 1 = \mathbf{31}$ proper subsets.
>         
>     - **Why**: Every set has $32$ total subsets, including the set itself ($A \subseteq A$), which must be excluded because a proper subset requires $B$ to have at least one extra element ($A \neq B$).
>         

> [!example] 📝 Boardwork 3: Evaluate Set Operations
> 
> Let $U = \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$, $A = \{1, 3, 5, 7, 9\}$, and $B = \{1, 2, 3, 4, 5\}$. Find:
> 
>   
> 
> 4. $A \cup B$ and $A \cap B$
>     
> 5. $A - B$ and $B - A$
>     
> 6. $A'$ and $(A \cup B)'$
>     
> 7. $A \oplus B$ _(written $A + B$ on the slide: items in $A$ or $B$, but not both)_
>     

> [!check]- ✅ Answer & Solution (Boardwork 3)
> 
>   
> 
> 8. $A \cup B = \mathbf{\{1, 2, 3, 4, 5, 7, 9\}}$ and $A \cap B = \mathbf{\{1, 3, 5\}}$
>     
> 9. $A - B = \mathbf{\{7, 9\}}$ and $B - A = \mathbf{\{2, 4\}}$
>     
> 10. $A' = \mathbf{\{2, 4, 6, 8, 10\}}$ and $(A \cup B)' = \mathbf{\{6, 8, 10\}}$
>     
> 11. $A \oplus B = (A - B) \cup (B - A) = \mathbf{\{2, 4, 7, 9\}}$
>     

> [!example] 📝 Boardwork 4: Draw & Shade Three-Set Venn Diagrams
> 
> Shade the region corresponding to each expression on a three-circle Venn diagram (Top-Left: $A$, Top-Right: $B$, Bottom: $C$):
> 
>   
> 
> 12. $(A \cap B) - C$
>     
> 13. $A \cap (B \cup C)$
>     
> 14. $(A \cup B \cup C)'$
>     

> [!check]- ✅ Answer & Solution (Boardwork 4)
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
> A
> 
> B
> 
> C
> 
> 15. (A ∩ B) - C
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
> A
> 
> B
> 
> C
> 
> 16. A ∩ (B ∪ C)
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
>   
> 
> A
> 
> B
> 
> C
> 
> 17. (A ∪ B ∪ C)'
> 
>   
> 
> - **1. $(A \cap B) - C$**: Shade **only the upper petal** where $A$ and $B$ overlap, stopping above the central triple-overlap core shared with $C$.
>     
> - **2. $A \cap (B \cup C)$**: Shade **all three inner overlap regions inside $A$** ($A \cap B$ only, $A \cap C$ only, and $A \cap B \cap C$)—leaving only the outer "$A$-only" crescent unshaded.
>     
> - **3. $(A \cup B \cup C)'$**: Shade the **entire rectangular background outside** all three circles.
>     

> [!example] 📝 Boardwork 5: Solve Counting Problems Using Sets
> 
>   
> 
> - **Problem 1 (Coding Languages)**: Out of $40$ students in a lab, $25$ know Python ($P$), $19$ know Java ($J$), and $8$ know both languages. Find: (a) how many know Python or Java; (b) how many know Python only; (c) how many know neither.
>     
> - **Problem 2 (Minimum Overlap)**: A survey shows $70\%$ of students visited a museum ($M$) and $80\%$ visited a science centre ($S$). At least what percentage of students visited both places?
>     

> [!check]- ✅ Answer & Solution (Boardwork 5)
> 
> **Problem 1:**
> 
>   
> 
> - **(a) Python or Java ($\lvert P \cup J \rvert$)**: Using [[#^formula-pie-2|Inclusion-Exclusion]], $\lvert P \cup J \rvert = 25 + 19 - 8 = \mathbf{36}$ students.
>     
> - **(b) Python only ($\lvert P - J \rvert$)**: Using [[#^formula-diff-card|Set Difference]], $\lvert P - J \rvert = 25 - 8 = \mathbf{17}$ students.
>     
> - **(c) Neither ($\lvert (P \cup J)' \rvert$)**: $\lvert U \rvert - \lvert P \cup J \rvert = 40 - 36 = \mathbf{4}$ students.
>     
> 
> **Problem 2:**
> 
>   
> 
> - Because the total combined percentage cannot exceed $100\%$ ($\lvert M \cup S \rvert \le 100\%$), rearrange Inclusion-Exclusion:
>     
> 
> $$\lvert M \cap S \rvert = \lvert M \rvert + \lvert S \rvert - \lvert M \cup S \rvert \ge 70\% + 80\% - 100\% = \mathbf{50\%}$$
> 
> - At least **$50\%$** of students visited both places.
>     

> [!example] 📝 Seatwork 6: Three-Set Cardinality & Venn Application
> 
> A lunch survey of $100$ students recorded dessert choices: $45$ ate ice cream ($I$), $38$ ate cake ($C$), and $30$ ate fruit ($F$). Furthermore, $15$ ate $I \cap C$, $12$ ate $I \cap F$, $10$ ate $C \cap F$, and $5$ ate all three ($I \cap C \cap F$).
> 
>   
> 
> 1. Draw a $3$-circle Venn diagram and label the count in each of the $8$ regions.
>     
> 2. How many students ate **only ice cream**?
>     
> 3. How many students **skipped dessert completely**?
>     

> [!check]- ✅ Answer & Solution (Seatwork 6)
> 
> **Step 1 — Work Inside-Out to Fill All 8 Regions:**
> 
>   
> 
> - **All three ($I \cap C \cap F$)**: **$5$**
>     
> - **$I \cap C$ only**: $15 - 5 = \mathbf{10}$
>     
> - **$I \cap F$ only**: $12 - 5 = \mathbf{7}$
>     
> - **$C \cap F$ only**: $10 - 5 = \mathbf{5}$
>     
> - **Ice cream ($I$) only**: $45 - (10 + 7 + 5) = \mathbf{23}$
>     
> - **Cake ($C$) only**: $38 - (10 + 5 + 5) = \mathbf{18}$
>     
> - **Fruit ($F$) only**: $30 - (7 + 5 + 5) = \mathbf{13}$
>     
> - **Outside / Skipped dessert ($(I \cup C \cup F)'$)**: $100 - (23 + 18 + 13 + 10 + 7 + 5 + 5) = 100 - 81 = \mathbf{19}$
>     
> 
> **Final Answers:**
> 
>   
> 
> 1. All $8$ region counts are listed above (summing to $100$).
>     
> 2. Students who ate only ice cream: **$23$** students.
>     
> 3. Students who skipped dessert completely: **$19$** students _(verified via [[#^formula-pie-3|3-set PIE]]: $45 + 38 + 30 - 15 - 12 - 10 + 5 = 81$ ate dessert; $100 - 81 = 19$)_.
>     

> [!example] 📝 Boardwork 7: Perform Matrix Operations
> 
> Given matrices $A = \begin{bmatrix} 3 & 1 \\ 0 & 2 \end{bmatrix}$, $B = \begin{bmatrix} 4 & -1 \\ 2 & 5 \end{bmatrix}$, and $C = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 4 \end{bmatrix}$:
> 
>   
> 
> 4. Compute $A + B$ and $2A - B$.
>     
> 5. Compute the products $AB$ and $BA$. Are they equal?
>     
> 6. Compute the $2 \times 3$ product $AC$.
>     

> [!check]- ✅ Answer & Solution (Boardwork 7)
> 
>   
> 
> 7. **Matrix Addition & Linear Combination:**
>     
> 
> $$A + B = \begin{bmatrix} 3+4 & 1+(-1) \\ 0+2 & 2+5 \end{bmatrix} = \mathbf{\begin{bmatrix} 7 & 0 \\ 2 & 7 \end{bmatrix}}$$
> 
> $$2A - B = \begin{bmatrix} 6 & 2 \\ 0 & 4 \end{bmatrix} - \begin{bmatrix} 4 & -1 \\ 2 & 5 \end{bmatrix} = \mathbf{\begin{bmatrix} 2 & 3 \\ -2 & -1 \end{bmatrix}}$$
> 
> 8. **Products $AB$ vs. $BA$:**
>     
> 
> $$AB = \begin{bmatrix} 3(4)+1(2) & 3(-1)+1(5) \\ 0(4)+2(2) & 0(-1)+2(5) \end{bmatrix} = \mathbf{\begin{bmatrix} 14 & 2 \\ 4 & 10 \end{bmatrix}}$$
> 
> $$BA = \begin{bmatrix} 4(3)+(-1)(0) & 4(1)+(-1)(2) \\ 2(3)+5(0) & 2(1)+5(2) \end{bmatrix} = \mathbf{\begin{bmatrix} 12 & 2 \\ 6 & 12 \end{bmatrix}}$$
> 
> - **Are they equal?** **No**, $AB \neq BA$ (matrix multiplication is non-commutative).
>     
> 
> 3. **$2 \times 3$ Product $AC$:**
>     
> 
> $$AC = \begin{bmatrix} 3(1)+1(3) & 3(2)+1(1) & 3(0)+1(4) \\ 0(1)+2(3) & 0(2)+2(1) & 0(0)+2(4) \end{bmatrix} = \mathbf{\begin{bmatrix} 6 & 7 & 4 \\ 6 & 2 & 8 \end{bmatrix}}$$

> [!example] 📝 Boardwork 8: Build a Binary Set-Membership Matrix
> 
> Let $U = \{1, 2, 3, 4, 5\}$, $A = \{1, 3, 5\}$, and $B = \{2, 3, 4\}$.
> 
>   
> 
> - Fill in $1$ (in set) or $0$ (not in set) for Row $A$ and Row $B$.
>     
> - Write the binary row for $A \cup B$ using entrywise **OR**.
>     
> - Write the binary row for $A \cap B$ using entrywise **AND**.
>     

> [!check]- ✅ Answer & Solution (Boardwork 8)
> 
>   
> 
> |**Set \ Element**|**1**|**2**|**3**|**4**|**5**|**Corresponding Set**|
> |---|---|---|---|---|---|---|
> |**Row $A$**|**$1$**|**$0$**|**$1$**|**$0$**|**$1$**|$\{1, 3, 5\}$|
> |**Row $B$**|**$0$**|**$1$**|**$1$**|**$1$**|**$0$**|$\{2, 3, 4\}$|
> |**$A \cup B$ (OR)**|**$1$**|**$1$**|**$1$**|**$1$**|**$1$**|$\{1, 2, 3, 4, 5\} = U$|
> |**$A \cap B$ (AND)**|**$0$**|**$0$**|**$1$**|**$0$**|**$0$**|$\{3\}$|

> [!example] 📝 Seatwork 9: School Club Database Queries
> 
> Given club records:
> 
>   
> 
> - **Robotics**: $\{\text{Maya (11)}, \text{Noah (12)}\}$ | **Drama**: $\{\text{Liam (10)}, \text{Maya (11)}\}$ | **Chess**: $\{\text{Chloe (11)}\}$
>     
> 
> Find the result set for each query:
> 
>   
> 
> 1. $\text{Robotics} \cap \text{Drama}$ _(students in both clubs)_
>     
> 2. $(\text{Robotics} \cup \text{Chess}) - \text{Drama}$
>     
> 3. Students in Grade 11 who are **NOT** in Robotics
>     

> [!check]- ✅ Answer & Solution (Seatwork 9)
> 
>   
> 
> 4. $\text{Robotics} \cap \text{Drama} = \mathbf{\{\text{Maya}\}}$
>     
> 5. $(\text{Robotics} \cup \text{Chess}) - \text{Drama} = \{\text{Maya}, \text{Noah}, \text{Chloe}\} - \{\text{Liam}, \text{Maya}\} = \mathbf{\{\text{Noah}, \text{Chloe}\}}$
>     
> 6. $\text{Grade 11} - \text{Robotics} = \{\text{Maya}, \text{Chloe}\} - \{\text{Maya}, \text{Noah}\} = \mathbf{\{\text{Chloe}\}}$
>     

> [!example] 📝 Boardwork 10: Build a Music Recommendation Score
> 
> Given listener song sets:
> 
>   
> 
> - $\text{Alex} = \{S1, S2, S3, S4, S5\}$
>     
> - $\text{Sam} = \{S3, S4, S5, S6, S7\}$
>     
> - $\text{Taylor} = \{S1, S5, S8\}$
>     
> 
> 1. Compute [[#^formula-jaccard|Jaccard Similarity]] $J(\text{Alex}, \text{Sam})$ and $J(\text{Alex}, \text{Taylor})$.
>     
> 2. Which listener is a closer match to Alex?
>     
> 3. Using set difference, which songs should the AI recommend to Alex from that closer match?
>     

> [!check]- ✅ Answer & Solution (Boardwork 10)
> 
>   
> 
> 4. **Jaccard Similarity Scores:**
>     
>     - **Alex & Sam**: $\text{Alex} \cap \text{Sam} = \{S3, S4, S5\}$ (size $3$); $\text{Alex} \cup \text{Sam} = \{S1, S2, S3, S4, S5, S6, S7\}$ (size $7$).
>         
> 
> $$J(\text{Alex}, \text{Sam}) = \frac{3}{7} \approx \mathbf{42.9\%}$$
> 
> - **Alex & Taylor**: $\text{Alex} \cap \text{Taylor} = \{S1, S5\}$ (size $2$); $\text{Alex} \cup \text{Taylor} = \{S1, S2, S3, S4, S5, S8\}$ (size $6$).
>     
> 
> $$J(\text{Alex}, \text{Taylor}) = \frac{2}{6} = \frac{1}{3} \approx \mathbf{33.3\%}$$
> 
> 2. **Closer Match**: **Sam** ($\frac{3}{7} > \frac{1}{3}$).
>     
> 3. **Recommended Songs**: $\text{Sam} - \text{Alex} = \mathbf{\{S6, S7\}}$.
>     

> [!example] 📝 Seatwork 11: Computer Vision (IoU) Accuracy
> 
> Suppose Actual Pedestrian box $\lvert A \rvert = 150$ grid squares, AI Prediction box $\lvert P \rvert = 170$ grid squares, and their overlap $\lvert A \cap P \rvert = 90$ grid squares.
> 
>   
> 
> 1. Find the total combined area $\lvert A \cup P \rvert$.
>     
> 2. Compute [[#^formula-iou|Intersection over Union]]: $\text{IoU} = \frac{\lvert A \cap P \rvert}{\lvert A \cup P \rvert}$.
>     
> 3. If the safety threshold requires $\text{IoU} \ge 0.50$, does this detection pass?
>     

> [!check]- ✅ Answer & Solution (Seatwork 11)
> 
>   
> 
> 4. **Combined Area**: $\lvert A \cup P \rvert = 150 + 170 - 90 = \mathbf{230}$ grid squares.
>     
> 5. **IoU Score**: $\text{IoU} = \frac{90}{230} = \frac{9}{23} \approx \mathbf{0.391}$ ($39.1\%$).
>     
> 6. **Safety Pass Check**: **No, it fails** ($0.391 < 0.50$).
>     

> [!example] 📝 Boardwork 12: Final Synthesis Challenge — AI Dataset Audit & Matrix Check
> 
> An image dataset $U = \{\text{img1}, \text{img2}, \text{img3}, \text{img4}, \text{img5}, \text{img6}\}$ is split into Training set $T = \{\text{img1}, \text{img2}, \text{img3}, \text{img4}\}$ and Validation set $V = \{\text{img4}, \text{img5}, \text{img6}\}$.
> 
>   
> 
> 7. Find the data leakage set $T \cap V$.
>     
> 8. Write the $2 \times 6$ [[#^def-boolean-matrix|binary membership matrix]] for $T$ and $V$.
>     
> 9. Find $(T \cup V)'$ to check if any image was left out.
>     

> [!check]- ✅ Answer & Solution (Boardwork 12)
> 
> 10. **Data Leakage Set**: $T \cap V = \mathbf{\{\text{img4}\}}$ _(the split is invalid because `img4` appears in both sets, leaking validation data into training)_.
>     
> 11. **$2 \times 6$ Binary Membership Matrix** (columns ordered $\text{img1}$ through $\text{img6}$):
>     
> 
> $$\begin{bmatrix} 1 & 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 & 1 \end{bmatrix}$$
> 
> 12. **Unassigned Images Check**: $T \cup V = U$, so $(T \cup V)' = \mathbf{\emptyset}$ _(zero images were left out)_.
>     


