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

<svg viewBox="0 0 640 205" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 98%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="193" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">CONDITIONAL TRANSFORMATIONS &amp; LOGICAL EQUIVALENCE SQUARE</text>
  <rect x="32" y="44" width="230" height="54" rx="8" fill="#10b981" fill-opacity="0.16" stroke="#34d399" stroke-width="1.8" />
  <text x="147" y="67" fill="#34d399" font-size="13.5" font-weight="bold" text-anchor="middle">Original:  A → B</text>
  <text x="147" y="85" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">A is sufficient for B</text>
  <rect x="378" y="44" width="230" height="54" rx="8" fill="#f59e0b" fill-opacity="0.14" stroke="#fbbf24" stroke-width="1.6" />
  <text x="493" y="67" fill="#fbbf24" font-size="13.5" font-weight="bold" text-anchor="middle">Converse:  B → A</text>
  <text x="493" y="85" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">Swaps antecedent &amp; consequent</text>
  <rect x="32" y="134" width="230" height="54" rx="8" fill="#f59e0b" fill-opacity="0.14" stroke="#fbbf24" stroke-width="1.6" />
  <text x="147" y="157" fill="#fbbf24" font-size="13.5" font-weight="bold" text-anchor="middle">Inverse:  ¬A → ¬B</text>
  <text x="147" y="175" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">Negates both sides</text>
  <rect x="378" y="134" width="230" height="54" rx="8" fill="#10b981" fill-opacity="0.16" stroke="#34d399" stroke-width="1.8" />
  <text x="493" y="157" fill="#34d399" font-size="13.5" font-weight="bold" text-anchor="middle">Contrapositive:  ¬B → ¬A</text>
  <text x="493" y="175" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">Swaps AND negates both</text>
  <line x1="262" y1="88" x2="378" y2="144" stroke="#34d399" stroke-width="2" />
  <line x1="262" y1="144" x2="378" y2="88" stroke="#fbbf24" stroke-width="2" stroke-dasharray="4 3" />
  <rect x="276" y="103" width="88" height="22" rx="4" fill="#10b981" fill-opacity="0.22" stroke="#34d399" stroke-width="1.2" />
  <text x="320" y="118" fill="#34d399" font-size="10.5" font-weight="bold" text-anchor="middle">≡ Equivalent</text>
</svg>

*Logical equivalence pairs among the four conditional transformations: Original ≡ Contrapositive (solid green) and Converse ≡ Inverse (dashed amber). Adapted from Discrete Structures [CO1] Lecture 1 & Hein §6.1*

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

<svg viewBox="0 0 640 165" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 98%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="153" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">ELEMENTARY DIGITAL LOGIC GATES (AND, OR, NOT)</text>
  <rect x="20" y="42" width="188" height="104" rx="8" fill="#3b82f6" fill-opacity="0.1" stroke="#60a5fa" stroke-width="1.5" />
  <text x="114" y="60" fill="#60a5fa" font-size="11.5" font-weight="bold" text-anchor="middle">AND Gate (x · y)</text>
  <line x1="48" y1="82" x2="80" y2="82" stroke="currentColor" stroke-width="1.8" />
  <line x1="48" y1="106" x2="80" y2="106" stroke="currentColor" stroke-width="1.8" />
  <path d="M 80 72 L 106 72 A 22 22 0 0 1 106 116 L 80 116 Z" fill="#3b82f6" fill-opacity="0.25" stroke="#60a5fa" stroke-width="2" />
  <line x1="128" y1="94" x2="162" y2="94" stroke="currentColor" stroke-width="1.8" />
  <text x="114" y="136" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">1 only when both = 1</text>
  <rect x="226" y="42" width="188" height="104" rx="8" fill="#10b981" fill-opacity="0.1" stroke="#34d399" stroke-width="1.5" />
  <text x="320" y="60" fill="#34d399" font-size="11.5" font-weight="bold" text-anchor="middle">OR Gate (x + y)</text>
  <line x1="254" y1="82" x2="290" y2="82" stroke="currentColor" stroke-width="1.8" />
  <line x1="254" y1="106" x2="290" y2="106" stroke="currentColor" stroke-width="1.8" />
  <path d="M 284 72 Q 314 72 338 94 Q 314 116 284 116 Q 296 94 284 72 Z" fill="#10b981" fill-opacity="0.25" stroke="#34d399" stroke-width="2" />
  <line x1="338" y1="94" x2="372" y2="94" stroke="currentColor" stroke-width="1.8" />
  <text x="320" y="136" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">1 if at least one = 1</text>
  <rect x="432" y="42" width="188" height="104" rx="8" fill="#a855f7" fill-opacity="0.1" stroke="#c084fc" stroke-width="1.5" />
  <text x="526" y="60" fill="#c084fc" font-size="11.5" font-weight="bold" text-anchor="middle">NOT Gate (x̄)</text>
  <line x1="464" y1="94" x2="496" y2="94" stroke="currentColor" stroke-width="1.8" />
  <polygon points="496,74 496,114 534,94" fill="#a855f7" fill-opacity="0.25" stroke="#c084fc" stroke-width="2" />
  <circle cx="539" cy="94" r="4.5" fill="none" stroke="#c084fc" stroke-width="2" />
  <line x1="544" y1="94" x2="576" y2="94" stroke="currentColor" stroke-width="1.8" />
  <text x="526" y="136" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">Inverts signal (0 ↔ 1)</text>
</svg>

*Standard IEEE logic gate symbols and input-output truth rules for AND, OR, and NOT gates. Adapted from Discrete Structures [CO1] Lecture 1 & Hein §9.2*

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
> <svg viewBox="0 0 600 185" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 80%; max-width: 100%; height: auto; margin: 12px auto; font-family: sans-serif;">
>   <rect x="6" y="6" width="588" height="173" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
>   <text x="36" y="48" fill="#60a5fa" font-size="14" font-weight="bold">x</text>
>   <text x="36" y="138" fill="#34d399" font-size="14" font-weight="bold">y</text>
>   <line x1="52" y1="43" x2="310" y2="43" stroke="#60a5fa" stroke-width="1.8" />
>   <circle cx="96" cy="43" r="3.5" fill="#60a5fa" />
>   <path d="M 96 43 L 96 112 L 136 112" fill="none" stroke="#60a5fa" stroke-width="1.8" />
>   <polygon points="136,100 136,124 164,112" fill="#a855f7" fill-opacity="0.25" stroke="#c084fc" stroke-width="1.8" />
>   <circle cx="168" cy="112" r="3.5" fill="none" stroke="#c084fc" stroke-width="1.8" />
>   <line x1="172" y1="112" x2="310" y2="112" stroke="#c084fc" stroke-width="1.8" />
>   <line x1="52" y1="133" x2="310" y2="133" stroke="#34d399" stroke-width="1.8" />
>   <circle cx="116" cy="133" r="3.5" fill="#34d399" />
>   <path d="M 116 133 L 116 64 L 186 64" fill="none" stroke="#34d399" stroke-width="1.8" />
>   <polygon points="186,52 186,76 214,64" fill="#a855f7" fill-opacity="0.25" stroke="#c084fc" stroke-width="1.8" />
>   <circle cx="218" cy="64" r="3.5" fill="none" stroke="#c084fc" stroke-width="1.8" />
>   <line x1="222" y1="64" x2="310" y2="64" stroke="#c084fc" stroke-width="1.8" />
>   <path d="M 310 35 L 336 35 A 19 19 0 0 1 336 73 L 310 73 Z" fill="#3b82f6" fill-opacity="0.22" stroke="#60a5fa" stroke-width="1.8" />
>   <text x="328" y="58" fill="currentColor" font-size="10" font-weight="bold" text-anchor="middle">AND</text>
>   <path d="M 310 104 L 336 104 A 19 19 0 0 1 336 142 L 310 142 Z" fill="#3b82f6" fill-opacity="0.22" stroke="#60a5fa" stroke-width="1.8" />
>   <text x="328" y="127" fill="currentColor" font-size="10" font-weight="bold" text-anchor="middle">AND</text>
>   <path d="M 355 54 L 395 54 L 395 78 L 430 78" fill="none" stroke="currentColor" stroke-width="1.8" />
>   <path d="M 355 123 L 395 123 L 395 98 L 430 98" fill="none" stroke="currentColor" stroke-width="1.8" />
>   <path d="M 424 68 Q 454 68 476 88 Q 454 108 424 108 Q 436 88 424 68 Z" fill="#10b981" fill-opacity="0.22" stroke="#34d399" stroke-width="1.8" />
>   <text x="450" y="92" fill="currentColor" font-size="10" font-weight="bold" text-anchor="middle">OR</text>
>   <line x1="476" y1="88" x2="512" y2="88" stroke="#fbbf24" stroke-width="2" />
>   <text x="520" y="93" fill="#fbbf24" font-size="13" font-weight="bold">F(x,y)</text>
> </svg>

---

