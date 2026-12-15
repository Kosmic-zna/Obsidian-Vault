# 🏛️ Discrete Structures [CO1] — Lesson 2: Set Theory, Matrices, & AI Applications (Expanded)

> [!info] 📚 Source Integration
> This reviewer combines your **Lecture PPT Notes** with supplemental material from **James L. Hein, *Discrete Structures, Logic, and Computability* (4th Ed.)**—specifically **Section 1.2** (*Sets*), **Section 1.3** (*Matrices & Arrays*), and **Section 9.2** (*Boolean Algebra & Set Identities*)—aligned with the **CS101-1 Course Syllabus** (Topic 2: Sets [CO1]).

---

## 📦 1. Foundations, Set Notation & Number Domains

> [!bug] 🚨 Lecture Material Discrepancy
> Several slides in the lecture deck drop Unicode mathematical symbols during export (rendering `b V` instead of $b \notin V$, `( )` instead of $\emptyset$, and `A B` instead of $A \cap B$), and Boardwork 3 writes symmetric difference as $A + B$ rather than the standard $A \oplus B$. Use standard symbols ($\notin, \emptyset, \cap, \oplus$) in written proofs and exams unless an instructor explicitly specifies otherwise.

### 🔹 Core Definitions

- ⤷ **Set**: A well-defined collection of distinct, unordered objects where duplicates and sequence carry no significance. ^def-set
  - ↳ **Element (Member)**: An individual object belonging to a [[#^def-set|set]], denoted $x \in A$ ("$x$ is an element of $A$") or $x \notin A$ ("$x$ is not an element of $A$"). For multiple elements, write $x, y \in A$. ^def-element
  - ↳ **Singleton Set**: A [[#^def-set|set]] containing exactly one element, such as $\{a\}$ or $\{\emptyset\}$. ^def-singleton
  - ↳ **Set Equality ($A = B$)**: Two sets are equal if and only if they contain the exact same distinct elements ($A \subseteq B$ and $B \subseteq A$), regardless of listing order or repetition. ^def-set-equality
  - ↳ **Finite vs. Infinite Set** *(Ebook §1.2)*: A set is **finite** if counting its elements terminates at some natural number $n$ (its [[#^def-cardinality|cardinality]]); otherwise, it is **infinite**. ^def-finite-infinite
  > → *Example*: $\{1, 2, 3\} = \{3, 1, 2\} = \{1, 2, 2, 3\}$ all represent the exact same set of three elements.

> [!tip] 💡 Intuition & Mental Model — The Unordered Bag of Unique Items
> Think of a `set` as an *unordered bag of unique items where only membership—never order or duplicates—matters*. Tossing a duplicate item into the bag does not change its contents, and shaking the bag does not create a new set.

### 🔹 Methods of Representing Sets

| Representation Form | Formal Structure | Worked Example | Best Used When |
| :--- | :--- | :--- | :--- |
| **Roster (Listing) Form** | Lists every distinct element explicitly inside curly braces $\{ \dots \}$ | $V = \{a, e, i, o, u\}$ | The set is small and finite. |
| **Set-Builder Form** | Specifies a defining rule or predicate $P(x)$ that elements must satisfy: $\{x \mid P(x)\}$ | $E = \{x \mid x \text{ is an even integer}\}$ | The set is large, infinite, or pattern-driven. |

^ref-set-representations

### 🔹 Special & Standard Number Sets

- ⤷ **Empty Set (Null Set)**: The unique [[#^def-set|set]] containing zero elements, denoted $\emptyset$ or $\{\}$. ^def-empty-set
- ⤷ **Universal Set ($U$ / Universe of Discourse)**: The overarching domain containing every object under consideration for a given problem. ^def-universal-set
- ⤷ **Standard Number Domains**:
  - ↳ **Natural Numbers ($\mathbb{N}$)**: $\{0, 1, 2, 3, \dots\}$ *(in discrete mathematics and computer science, $0$ is included in $\mathbb{N}$; $\mathbb{Z}^+$ or $\mathbb{N}^+$ denotes $\{1, 2, 3, \dots\}$)*. ^def-natural-numbers
  - ↳ **Integers ($\mathbb{Z}$)**: $\{\dots, -2, -1, 0, 1, 2, \dots\}$. ^def-integers
  - ↳ **Rational Numbers ($\mathbb{Q}$)**: All fractions $\frac{p}{q}$ where $p, q \in \mathbb{Z}$ and $q \neq 0$. ^def-rationals
  - ↳ **Real Numbers ($\mathbb{R}$)**: All rational and irrational numbers along the continuous number line. ^def-reals

> [!warning] ⚠️ Exam Trap: $\emptyset$ vs. $\{\emptyset\}$
> The [[#^def-empty-set|empty set]] $\emptyset$ has **$0$ elements** (an empty box). By contrast, $\{\emptyset\}$ is a [[#^def-singleton|singleton set]] containing **$1$ element** (a box holding an empty box inside it). Never treat them as identical: $\emptyset \in \{\emptyset\}$ is **True**, and $\emptyset \subseteq \{\emptyset\}$ is also **True**, but $\emptyset = \{\emptyset\}$ is **False**.

> [!info] 📖 Textbook Note: Why "Well-Defined" Matters (Russell's Paradox & Multisets) *(Ebook §1.2)*
> - **Russell's Paradox**: Unrestricted self-reference—such as defining $T = \{A \mid A \notin A\}$ (the set of all sets that do not contain themselves)—creates a logical contradiction ($T \in T \iff T \notin T$). Requiring sets to be *well-defined* (or stratified by types) prevents paradoxes.
> - **Bags (Multisets)**: Unlike standard sets, a **bag** (denoted with square brackets, e.g., $[2, 2, 3]$) permits repeated elements while still ignoring order, making it useful for prime factorisations such as $p(12) = [2, 2, 3]$.

---

## 🪆 2. Subsets, Venn Diagrams & Power Sets

### 🔹 Subsets & Set Containment

- ⤷ **Subset ($A \subseteq B$)**: Set $A$ is a subset of $B$ if every single element in $A$ is also inside $B$ ($\forall x (x \in A \rightarrow x \in B)$). ^def-subset
  - ↳ **Universal Empty Subset Axiom**: The [[#^def-empty-set|empty set]] is vacuously a subset of every set ($\emptyset \subseteq A$), because there is no element inside $\emptyset$ that could possibly violate the condition. ^rule-empty-subset
  - ↳ **Reflexive Subset Property**: Every set is a subset of itself ($A \subseteq A$). ^rule-reflexive-subset
  - ↳ **Venn Diagram** *(Ebook §1.2)*: A visual diagram named after logician John Venn using closed curves inside a rectangle ($U$) to represent sets, containment, and overlap. ^def-venn-diagram
- ⤷ **Proper Subset ($A \subset B$)**: Set $A$ is a [[#^def-subset|subset]] of $B$, AND $B$ contains at least one extra element not found in $A$ ($A \subseteq B$ and $A \neq B$). ^def-proper-subset

<svg viewBox="0 0 640 205" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 80%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="193" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">PROPER SUBSET CONTAINMENT (A ⊂ B INSIDE UNIVERSAL SET U)</text>
  <rect x="24" y="42" width="350" height="142" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.4" stroke-width="1.6" />
  <text x="38" y="62" fill="currentColor" opacity="0.75" font-size="13" font-weight="bold">U</text>
  <ellipse cx="204" cy="115" rx="142" ry="56" fill="#14b8a6" fill-opacity="0.16" stroke="#2dd4bf" stroke-width="2" />
  <text x="316" y="76" fill="#2dd4bf" font-size="14" font-weight="bold">B</text>
  <circle cx="164" cy="115" r="40" fill="#f59e0b" fill-opacity="0.24" stroke="#fbbf24" stroke-width="2" />
  <text x="164" y="120" fill="#fbbf24" font-size="15" font-weight="bold" text-anchor="middle">A</text>
  <circle cx="272" cy="118" r="4.5" fill="#f87171" />
  <text x="282" y="122" fill="#f87171" font-size="12.5" font-weight="bold">x ∈ B, x ∉ A</text>
  <rect x="392" y="42" width="224" height="142" rx="8" fill="#3b82f6" fill-opacity="0.08" stroke="#60a5fa" stroke-width="1.5" />
  <text x="504" y="68" fill="#60a5fa" font-size="12.5" font-weight="bold" text-anchor="middle">Two Conditions for A ⊂ B</text>
  <text x="504" y="96" fill="#34d399" font-size="11.5" font-weight="bold" text-anchor="middle">1. Every item in A is in B</text>
  <text x="504" y="114" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">(A ⊆ B holds)</text>
  <text x="504" y="142" fill="#f87171" font-size="11.5" font-weight="bold" text-anchor="middle">2. B has ≥ 1 extra item</text>
  <text x="504" y="160" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">(A ≠ B guaranteed)</text>
</svg>

*Venn diagram illustrating proper subset containment ($A \subset B$) where $A$ sits entirely inside $B$ and $B$ contains at least one extra element outside $A$. Adapted from Discrete Structures [CO1] Topic 2: Sets, Slide 4*

### 🔹 Proof Strategies for Subsets & Equality *(Ebook §1.2)*

| Statement to Prove | Formal Proof Strategy |
| :--- | :--- |
| $A \subseteq B$ | Let $x$ be an arbitrary element with $x \in A$; deduce step-by-step that $x \in B$. |
| $A \not\subseteq B$ | Find a single counterexample element $x$ such that $x \in A$ and $x \notin B$. |
| $A = B$ **(Double-Inclusion)** | Prove **both** $A \subseteq B$ and $B \subseteq A$. |

^ref-subset-proofs

### 🔹 Power Sets 𝒫(A)

- ⤷ **Power Set ($\mathcal{P}(A)$ or $\text{power}(A)$)**: The collection of all possible [[#^def-subset|subsets]] of set $A$ (always including $\emptyset$ and $A$ itself). ^def-power-set

$$\lvert \mathcal{P}(A) \rvert = 2^n \qquad \text{and} \qquad \text{Proper Subsets} = 2^n - 1$$

^formula-powerset

> → *Example*: Given $A = \{1, 2\}$ ($n = 2$), its power set contains $2^2 = 4$ subsets: $\mathcal{P}(A) = \{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$. Subtracting $A$ itself leaves $2^2 - 1 = 3$ proper subsets.

> [!tip] 💡 Intuition & Mental Model — The Binary Light-Switch Model
> To build a subset of an $n$-element set, walk down the list of items and flip a switch for each: **Include ($1$)** or **Exclude ($0$)**. With $2$ choices per item across $n$ items, there are $2 \times 2 \times \dots \times 2 = 2^n$ possible subsets.

---

## ⚙️ 3. Set Operations & Set Identities

### 🔹 Master Set Operations Reference

Let $U = \{1, 2, 3, 4, 5, 6, 7\}$, $A = \{1, 2, 3, 4\}$, and $B = \{3, 4, 5, 6\}$.

<svg viewBox="0 0 640 195" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 80%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="183" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">SET OPERATIONS IN ACTION: U = {1, 2, 3, 4, 5, 6, 7}</text>
  <rect x="20" y="42" width="330" height="136" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1.5" />
  <text x="34" y="60" fill="currentColor" opacity="0.7" font-size="11.5" font-weight="bold">U</text>
  <circle cx="148" cy="112" r="52" fill="#3b82f6" fill-opacity="0.16" stroke="#60a5fa" stroke-width="2" />
  <circle cx="222" cy="112" r="52" fill="#10b981" fill-opacity="0.16" stroke="#34d399" stroke-width="2" />
  <text x="108" y="62" fill="#60a5fa" font-size="13" font-weight="bold">A</text>
  <text x="256" y="62" fill="#34d399" font-size="13" font-weight="bold">B</text>
  <text x="122" y="108" fill="currentColor" font-size="13" font-weight="bold" text-anchor="middle">1</text>
  <text x="122" y="126" fill="currentColor" font-size="13" font-weight="bold" text-anchor="middle">2</text>
  <text x="185" y="108" fill="#fbbf24" font-size="13" font-weight="bold" text-anchor="middle">3</text>
  <text x="185" y="126" fill="#fbbf24" font-size="13" font-weight="bold" text-anchor="middle">4</text>
  <text x="248" y="108" fill="currentColor" font-size="13" font-weight="bold" text-anchor="middle">5</text>
  <text x="248" y="126" fill="currentColor" font-size="13" font-weight="bold" text-anchor="middle">6</text>
  <text x="326" y="166" fill="#f87171" font-size="13" font-weight="bold">7</text>
  <rect x="366" y="42" width="254" height="136" rx="8" fill="#3b82f6" fill-opacity="0.06" stroke="currentColor" stroke-opacity="0.25" stroke-width="1.4" />
  <text x="380" y="64" fill="#60a5fa" font-size="11.5" font-weight="bold">A ∪ B = {1, 2, 3, 4, 5, 6}</text>
  <text x="380" y="86" fill="#fbbf24" font-size="11.5" font-weight="bold">A ∩ B = {3, 4}</text>
  <text x="380" y="108" fill="#34d399" font-size="11.5" font-weight="bold">A − B = {1, 2}  |  B − A = {5, 6}</text>
  <text x="380" y="130" fill="#f87171" font-size="11.5" font-weight="bold">A' = {5, 6, 7}</text>
  <text x="380" y="152" fill="#c084fc" font-size="11.5" font-weight="bold">A ⊕ B = {1, 2, 5, 6}</text>
</svg>

*Worked Venn partition showing union, intersection, set difference, complement, and symmetric difference for $A = \{1, 2, 3, 4\}$ and $B = \{3, 4, 5, 6\}$ inside $U = \{1, 2, 3, 4, 5, 6, 7\}$. Adapted from Discrete Structures [CO1] Topic 2: Sets, Slides 5–6*

| Operation | Symbol | Formal Definition | Worked Result ($A, B$ above) | Logic Bridge |
| :--- | :---: | :--- | :--- | :---: |
| **Union** | $A \cup B$ | $\{x \mid x \in A \text{ or } x \in B\}$ (all items combined) | $\{1, 2, 3, 4, 5, 6\}$ | Inclusive **OR** ($\vee$) |
| **Intersection** | $A \cap B$ | $\{x \mid x \in A \text{ and } x \in B\}$ (shared overlap only) | $\{3, 4\}$ | Strict **AND** ($\wedge$) |
| **Difference** | $A - B$ | $\{x \mid x \in A \text{ and } x \notin B\}$ ($A$ without $B$) | $\{1, 2\}$ *(while $B - A = \{5, 6\}$)* | $A \wedge \neg B$ |
| **Complement** | $A'$ or $\overline{A}$ | $\{x \in U \mid x \notin A\}$ (everything outside $A$) | $\{5, 6, 7\}$ | Negation **NOT** ($\neg$) |
| **Symmetric Difference** | $A \oplus B$ | $(A - B) \cup (B - A)$ (in one set only, not both) | $\{1, 2, 5, 6\}$ | Exclusive **XOR** ($\oplus$) |

^ref-set-operations

- ⤷ **Union ($A \cup B$)**: Combines every distinct element belonging to either $A$, $B$, or both. ^def-union
- ⤷ **Intersection ($A \cap B$)**: Extracts only the elements shared simultaneously by both $A$ and $B$. ^def-intersection
- ⤷ **Set Difference ($A - B$ or $A \setminus B$)**: Also called the *relative complement of $B$ in $A$*; contains elements in $A$ that are not in $B$. ^def-difference
- ⤷ **Complement ($A'$ or $\overline{A}$)**: Everything inside the [[#^def-universal-set|universal set]] $U$ that lies outside $A$ ($U - A$). ^def-complement
- ⤷ **Symmetric Difference ($A \oplus B$)**: Elements belonging to either $A$ or $B$, but not both; equivalently $(A \cup B) - (A \cap B)$. ^def-symmetric-difference
- ⤷ **Disjoint Sets**: Two sets with zero elements in common ($A \cap B = \emptyset$). ^def-disjoint
- ⤷ **Indexed Unions & Intersections** *(Ebook §1.2)*: For a collection of sets $A_1, A_2, \dots, A_n$: ^def-indexed-ops
  - ↳ $\bigcup_{k=1}^{n} A_k = A_1 \cup A_2 \cup \dots \cup A_n$ (elements in **at least one** $A_k$).
  - ↳ $\bigcap_{k=1}^{n} A_k = A_1 \cap A_2 \cap \dots \cap A_n$ (elements in **all** $A_k$).

### 🔹 Fundamental Set Identities (Boolean Algebra Bridge)

> [!info] 📖 Set Algebra vs. Propositional Logic *(Ebook §1.2 & §9.2)*
> Set operations obey the exact same algebraic laws as propositional logic and Boolean algebra (replacing $\cup \leftrightarrow \vee$, $\cap \leftrightarrow \wedge$, $' \leftrightarrow \neg$, $U \leftrightarrow T$, and $\emptyset \leftrightarrow F$):
> - **Identity Laws**: $A \cup \emptyset = A$ and $A \cap U = A$ ^rule-set-identity
> - **Domination Laws**: $A \cup U = U$ and $A \cap \emptyset = \emptyset$ ^rule-set-domination
> - **Idempotent & Double Complement**: $A \cup A = A$, $A \cap A = A$, and $(A')' = A$ ^rule-set-idempotent
> - **Commutative & Associative Laws**: $A \cup B = B \cup A$, $A \cap B = B \cap A$; $(A \cup B) \cup C = A \cup (B \cup C)$, $(A \cap B) \cap C = A \cap (B \cap C)$ ^rule-set-comm-assoc
> - **Absorption Laws**: $A \cap (A \cup B) = A$ and $A \cup (A \cap B) = A$ ^rule-set-absorption
> - **Distributive Laws**: $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ and $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$ ^rule-set-distributive
> - **De Morgan's Laws**: $(A \cup B)' = A' \cap B'$ and $(A \cap B)' = A' \cup B'$ ^rule-set-de-morgan

---

## 🔢 4. Cardinality & Counting Principles

- ⤷ **Cardinality ($\lvert S \rvert$)**: The number of distinct elements inside a finite set $S$. ^def-cardinality
- ⤷ **Principle of Inclusion-Exclusion (PIE)**: Prevents double-counting overlapping elements when merging finite sets. ^rule-pie

$$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$$

^formula-pie-2

$$\lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert$$

^formula-pie-3

- ⤷ **Minimum Overlap Inequality**: Because $\lvert A \cup B \rvert \le \lvert U \rvert$, rearranging PIE yields a lower bound on shared elements: $\lvert A \cap B \rvert \ge \lvert A \rvert + \lvert B \rvert - \lvert U \rvert$. ^rule-min-overlap
- ⤷ **Set Difference Cardinality Rule**: Counts elements exclusive to $A$ by subtracting the overlap (if $B \subseteq A$, this simplifies to $\lvert A \rvert - \lvert B \rvert$; if disjoint, $\lvert A \rvert$): ^formula-diff-card

$$\lvert A - B \rvert = \lvert A \rvert - \lvert A \cap B \rvert$$

- ⤷ **Infinite Set Cardinalities** *(Ebook §2.4)*:
  - ↳ **Countably Infinite**: Sets such as $\mathbb{N}$, $\mathbb{Z}$, and $\mathbb{Q}$ whose elements can be listed one-by-one in a bijection with $\mathbb{N}$ ($\lvert S \rvert = \lvert \mathbb{N} \rvert$). ^def-countable
  - ↳ **Uncountably Infinite**: Sets such as $\mathbb{R}$ and $\mathcal{P}(\mathbb{N})$ that are too dense to list one-by-one (proven via Cantor's diagonalisation). ^def-uncountable

> [!example] 🧪 Worked Example — Club Survey
> In a class, $18$ students play Basketball ($\lvert B \rvert = 18$), $14$ play Volleyball ($\lvert V \rvert = 14$), and $5$ play both ($\lvert B \cap V \rvert = 5$).
> - **Total playing either sport**: $\lvert B \cup V \rvert = 18 + 14 - 5 = \mathbf{27}$
> - **Basketball only**: $\lvert B - V \rvert = 18 - 5 = \mathbf{13}$

---

## 🧮 5. Matrices & Boolean Set-Membership Tables

- ⤷ **Matrix**: A rectangular grid of numbers arranged in $m$ horizontal rows and $n$ vertical columns (an $m \times n$ matrix), where entry $a_{ij}$ sits at Row $i$, Column $j$. ^def-matrix
  - ↳ **Matrix Addition ($A + B$)**: Add corresponding entries at identical $(i, j)$ positions; requires identical dimensions ($m \times n$). ^def-matrix-add
  - ↳ **Scalar Multiplication ($cA$)**: Multiply every entry $a_{ij}$ in matrix $A$ by scalar constant $c$. ^def-scalar-mult
  - ↳ **Matrix Multiplication ($AB$)**: Defined only when inner dimensions match ($A_{m \times k} \cdot B_{k \times n} = C_{m \times n}$). Each entry $c_{ij}$ is the dot product of Row $i$ of $A$ with Column $j$ of $B$: $c_{ij} = \sum_{r=1}^{k} a_{ir}b_{rj}$. ^def-matrix-mult

> [!warning] ⚠️ Exam Trap: Non-Commutativity of Matrices
> Unlike standard numbers, matrix multiplication is **not commutative**: in general, **$AB \neq BA$**. Always preserve left-to-right multiplication order.

> [!example] 🧪 Worked Example — $2 \times 2$ Matrix Multiplication
> Given $A = \begin{bmatrix} 2 & 3 \\ 1 & 4 \end{bmatrix}$ and $B = \begin{bmatrix} 5 & 1 \\ 2 & 6 \end{bmatrix}$:
> - $\text{Row 1, Col 1} = 2(5) + 3(2) = 16 \quad \mid \quad \text{Row 1, Col 2} = 2(1) + 3(6) = 20$
> - $\text{Row 2, Col 1} = 1(5) + 4(2) = 13 \quad \mid \quad \text{Row 2, Col 2} = 1(1) + 4(6) = 25$
>
> $$AB = \begin{bmatrix} 16 & 20 \\ 13 & 25 \end{bmatrix}$$

- ⤷ **Zero-One (Boolean) Set-Membership Matrix** *(Characteristic Function $\chi_S$ — Ebook §2.1)*: Represents subsets over a finite [[#^def-universal-set|universe]] $U$ by placing **$1$** if an element belongs to the set ($x \in S$) and **$0$** if it does not ($x \notin S$). ^def-boolean-matrix
  - ↳ **Union via Bitwise OR ($\vee$)**: Apply logical OR entry-by-entry across rows ($1 \vee 0 = 1$).
  - ↳ **Intersection via Bitwise AND ($\wedge$)**: Apply logical AND entry-by-entry across rows ($1 \wedge 0 = 0$).
  - ↳ **Complement via Bitwise NOT ($\neg$)**: Flip every bit ($1 \leftrightarrow 0$).

---

## 🚀 6. Computing, Databases, & AI/ML Applications

### 💻 Practical Software & Systems Engineering

- ⤷ **Relational Databases & SQL**: Database tables act as sets of records; SQL `UNION`, `INTERSECT`, and `EXCEPT` execute [[#^def-union|∪]], [[#^def-intersection|∩]], and [[#^def-difference|−]] directly on query result sets.
- ⤷ **Search Engines**: Searching `"cats AND dogs"` retrieves the [[#^def-intersection|intersection]] ($C \cap D$) of inverted-index document sets matching each keyword.
- ⤷ **Access Control & App Permissions**: Role-based permissions merge allowed privileges via [[#^def-union|union]] ($\cup$) and strip restricted actions via [[#^def-difference|set difference]] ($-$).

### 🤖 Artificial Intelligence & Machine Learning

- ⤷ **Disjoint Train/Test Splits**: Training data ($D_{\text{train}}$) and evaluation data ($D_{\text{test}}$) must be strictly [[#^def-disjoint|disjoint]] ($D_{\text{train}} \cap D_{\text{test}} = \emptyset$) to prevent data leakage and ensure the model generalises rather than memorises answers. ^def-data-leakage
- ⤷ **Recommendation Systems (Jaccard Similarity)**: Measures preference overlap between two users' item sets $A$ and $B$ on a $0$ to $1$ scale: ^formula-jaccard

$$J(A, B) = \frac{\lvert A \cap B \rvert}{\lvert A \cup B \rvert}$$

> → *Example*: If User $A = \{\text{Inception, Avatar, Matrix, Dune}\}$ and User $B = \{\text{Avatar, Dune, Interstellar, Tenet}\}$, then $\lvert A \cap B \rvert = 2$ and $\lvert A \cup B \rvert = 6$, giving $J(A, B) = \frac{2}{6} = \frac{1}{3} \approx 33.3\%$.

- ⤷ **Computer Vision — Intersection over Union (IoU)**: Evaluates object-detection bounding boxes by dividing the overlapping area of the ground-truth box ($A$) and predicted box ($P$) by their combined area: ^formula-iou

$$
\text{IoU} = \frac{\lvert A \cap P \rvert}{\lvert A \cup P \rvert}
$$

- ⤷ **AI Classifier Evaluation (Confusion Matrix Set Regions)**: Every prediction made by a binary classifier (such as a spam filter comparing Actual Spam $A$ against AI Predicted Spam $P$) lands in one of four mutually exclusive set regions: ^ref-confusion-matrix

<svg viewBox="0 0 640 205" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 80%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="193" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">AI CLASSIFIER CONFUSION MATRIX AS SET REGIONS</text>
  <rect x="20" y="42" width="320" height="142" rx="8" fill="#a855f7" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.35" stroke-width="1.5" />
  <text x="34" y="60" fill="#c084fc" font-size="11" font-weight="bold">TN: (A ∪ P)'</text>
  <circle cx="144" cy="114" r="54" fill="#14b8a6" fill-opacity="0.22" stroke="#2dd4bf" stroke-width="2" />
  <circle cx="218" cy="114" r="54" fill="#f59e0b" fill-opacity="0.22" stroke="#fbbf24" stroke-width="2" />
  <text x="92" y="64" fill="#2dd4bf" font-size="11.5" font-weight="bold">Actual (A)</text>
  <text x="218" y="64" fill="#fbbf24" font-size="11.5" font-weight="bold">Predicted (P)</text>
  <text x="115" y="112" fill="#2dd4bf" font-size="12" font-weight="bold" text-anchor="middle">FN</text>
  <text x="115" y="126" fill="currentColor" opacity="0.85" font-size="10" text-anchor="middle">A − P</text>
  <text x="181" y="112" fill="#34d399" font-size="12.5" font-weight="bold" text-anchor="middle">TP</text>
  <text x="181" y="126" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">A ∩ P</text>
  <text x="247" y="112" fill="#fbbf24" font-size="12" font-weight="bold" text-anchor="middle">FP</text>
  <text x="247" y="126" fill="currentColor" opacity="0.85" font-size="10" text-anchor="middle">P − A</text>
  <rect x="356" y="42" width="264" height="142" rx="8" fill="#3b82f6" fill-opacity="0.06" stroke="currentColor" stroke-opacity="0.25" stroke-width="1.4" />
  <text x="370" y="66" fill="#34d399" font-size="11.5" font-weight="bold">TP (A ∩ P): Spam caught</text>
  <text x="370" y="94" fill="#2dd4bf" font-size="11.5" font-weight="bold">FN (A − P): Spam missed (Type II)</text>
  <text x="370" y="122" fill="#fbbf24" font-size="11.5" font-weight="bold">FP (P − A): False alarm (Type I)</text>
  <text x="370" y="150" fill="#c084fc" font-size="11.5" font-weight="bold">TN (A ∪ P)': Safe email delivered</text>
</svg>

*Four mutually exclusive binary classifier evaluation regions mapped onto Actual ($A$) and Predicted ($P$) set circles. Adapted from Discrete Structures [CO1] Topic 2: Sets, Slide 11*

| Metric | Set Region | Plain-English Meaning |
| :--- | :---: | :--- |
| **True Positives (TP)** | $A \cap P$ | Actual spam correctly caught by the filter. |
| **False Negatives (FN)** | $A - P$ | Actual spam missed by the filter (Type II error). |
| **False Positives (FP)** | $P - A$ | Legitimate emails wrongly flagged as spam (Type I error). |
| **True Negatives (TN)** | $(A \cup P)'$ | Legitimate emails safely delivered to the inbox. |

---

## ✍️ 7. Worked Boardwork & Seatwork Compendium (1–12)

### 📝 Boardwork 1: Translate Between Roster & Set-Builder Forms

> [!example] 🧪 Boardwork 1 — Set Representations
> **Part A — Write in Roster (List) Form:**
> - $A = \{x \mid x \text{ is a positive integer less than } 7\}$
> - $B = \{x \mid x \text{ is a distinct letter in "MATHEMATICS"}\}$
> - $C = \{x \mid x \text{ is a positive factor of } 18\}$
>
> **Part B — Write in Set-Builder Form:**
> - $D = \{2, 4, 6, 8, 10\}$
> - $E = \{1, 4, 9, 16, 25, 36\}$
> - $F = \{5, 10, 15, 20, 25, \dots\}$

> [!check]- ✅ Answer & Solution (Boardwork 1)
> **Part A (Roster Form — see [[#^ref-set-representations|Methods of Representing Sets]]):**
> - $A = \mathbf{\{1, 2, 3, 4, 5, 6\}}$ *(Note: $0$ is neither positive nor negative, so positive integers begin at $1$.)*
> - $B = \mathbf{\{\text{M}, \text{A}, \text{T}, \text{H}, \text{E}, \text{I}, \text{C}, \text{S}\}}$ *(Duplicates $\text{M}, \text{A}, \text{T}$ are listed only once; $8$ distinct letters total.)*
> - $C = \mathbf{\{1, 2, 3, 6, 9, 18\}}$
>
> **Part B (Set-Builder Form):**
> - $D = \mathbf{\{x \mid x \text{ is a positive even integer } \le 10\}}$ *(or $\{2k \mid k \in \mathbb{Z}, 1 \le k \le 5\}$)*
> - $E = \mathbf{\{x \mid x = n^2 \text{ for } n \in \mathbb{Z}, 1 \le n \le 6\}}$
> - $F = \mathbf{\{x \mid x = 5k \text{ for } k \in \mathbb{Z}^+\}}$ *(all positive multiples of $5$)*

---

### 📝 Boardwork 2: Check Membership, Subsets & Power Sets

> [!example] 🧪 Boardwork 2 — Membership, Subsets & Power Sets
> 1. **True or False?** Let $S = \{2, 4, 6\}$. Decide if each statement is True or False:
>    - (a) $2 \in S$
>    - (b) $\{2\} \in S$
>    - (c) $\{2, 6\} \subseteq S$
>    - (d) $\emptyset \subseteq S$
> 2. **List All Subsets:** Write out the complete [[#^def-power-set|power set]] of $T = \{x, y, z\}$ and verify the count using $2^n$.
> 3. **Proper Subsets:** How many [[#^def-proper-subset|proper subsets]] does a set with $5$ elements have? Explain why.

> [!check]- ✅ Answer & Solution (Boardwork 2)
> 1. **Membership & Subset Checks ($S = \{2, 4, 6\}$):**
>    - (a) $2 \in S \rightarrow$ **True** ($2$ is an [[#^def-element|element]] inside $S$).
>    - (b) $\{2\} \in S \rightarrow$ **False** ($\{2\}$ is a *set*, not a raw number inside $S$; $\{2\} \subseteq S$ is true, whereas $\{2\} \in \mathcal{P}(S)$).
>    - (c) $\{2, 6\} \subseteq S \rightarrow$ **True** (every element in $\{2, 6\}$ belongs to $S$).
>    - (d) $\emptyset \subseteq S \rightarrow$ **True** (by the [[#^rule-empty-subset|Universal Empty Subset Axiom]]).
> 2. **[[#^def-power-set|Power Set]] of $T = \{x, y, z\}$ ($n = 3$):**
>    $$\mathcal{P}(T) = \mathbf{\{\emptyset, \{x\}, \{y\}, \{z\}, \{x, y\}, \{x, z\}, \{y, z\}, \{x, y, z\}\}}$$
>    - **Verification**: $2^3 = \mathbf{8}$ subsets total.
> 3. **[[#^def-proper-subset|Proper Subsets]] for $n = 5$:**
>    - Using the [[#^formula-powerset|proper subset formula]] ($2^n - 1$): $2^5 - 1 = 32 - 1 = \mathbf{31}$ proper subsets.
>    - **Why**: Every set has $32$ total subsets, including the set itself ($A \subseteq A$), which must be excluded because a proper subset requires $B$ to have at least one extra element ($A \neq B$).

---

### 📝 Boardwork 3: Evaluate Set Operations

> [!example] 🧪 Boardwork 3 — Computing Set Operations
> Let $U = \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$, $A = \{1, 3, 5, 7, 9\}$, and $B = \{1, 2, 3, 4, 5\}$. Find:
> 1. $A \cup B$ and $A \cap B$
> 2. $A - B$ and $B - A$
> 3. $A'$ and $(A \cup B)'$
> 4. $A \oplus B$ *(written $A + B$ on the slide: items in $A$ or $B$, but not both)*

> [!check]- ✅ Answer & Solution (Boardwork 3)
> 1. $A \cup B = \mathbf{\{1, 2, 3, 4, 5, 7, 9\}}$ and $A \cap B = \mathbf{\{1, 3, 5\}}$
> 2. $A - B = \mathbf{\{7, 9\}}$ and $B - A = \mathbf{\{2, 4\}}$
> 3. $A' = \mathbf{\{2, 4, 6, 8, 10\}}$ and $(A \cup B)' = \mathbf{\{6, 8, 10\}}$
> 4. $A \oplus B = (A - B) \cup (B - A) = \mathbf{\{2, 4, 7, 9\}}$

---

### 📝 Boardwork 4: Draw & Shade Three-Set Venn Diagrams

> [!example] 🧪 Boardwork 4 — Shading 3-Set Venn Regions
> Shade the region corresponding to each expression on a three-circle [[#^def-venn-diagram|Venn diagram]] (Top-Left: $A$, Top-Right: $B$, Bottom: $C$):
> 1. $(A \cap B) - C$
> 2. $A \cap (B \cup C)$
> 3. $(A \cup B \cup C)'$

> [!check]- ✅ Answer & Solution (Boardwork 4)
> <svg viewBox="0 0 660 220" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 80%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
>   <defs>
>     <clipPath id="bw4-cA"><circle cx="88" cy="78" r="44" /></clipPath>
>     <clipPath id="bw4-cB"><circle cx="132" cy="78" r="44" /></clipPath>
>     <mask id="bw4-m1">
>       <rect x="0" y="0" width="220" height="220" fill="white" />
>       <circle cx="110" cy="116" r="44" fill="black" />
>     </mask>
>     <clipPath id="bw4-cA2"><circle cx="308" cy="78" r="44" /></clipPath>
>     <mask id="bw4-m3">
>       <rect x="446" y="10" width="208" height="170" rx="8" fill="white" />
>       <circle cx="528" cy="78" r="44" fill="black" />
>       <circle cx="572" cy="78" r="44" fill="black" />
>       <circle cx="550" cy="116" r="44" fill="black" />
>     </mask>
>   </defs>
>   <rect x="6" y="10" width="208" height="170" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1.5" />
>   <g clip-path="url(#bw4-cA)" mask="url(#bw4-m1)">
>     <circle cx="132" cy="78" r="44" fill="#10b981" fill-opacity="0.55" />
>   </g>
>   <circle cx="88" cy="78" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <circle cx="132" cy="78" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <circle cx="110" cy="116" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <text x="52" y="42" fill="currentColor" font-size="12" font-weight="bold">A</text>
>   <text x="162" y="42" fill="currentColor" font-size="12" font-weight="bold">B</text>
>   <text x="110" y="173" fill="currentColor" font-size="12" font-weight="bold" text-anchor="middle">C</text>
>   <text x="110" y="204" fill="#34d399" font-size="12" font-weight="bold" text-anchor="middle">1. (A ∩ B) − C</text>
>   <rect x="226" y="10" width="208" height="170" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1.5" />
>   <g clip-path="url(#bw4-cA2)">
>     <circle cx="352" cy="78" r="44" fill="#3b82f6" fill-opacity="0.55" />
>     <circle cx="330" cy="116" r="44" fill="#3b82f6" fill-opacity="0.55" />
>   </g>
>   <circle cx="308" cy="78" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <circle cx="352" cy="78" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <circle cx="330" cy="116" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <text x="272" y="42" fill="currentColor" font-size="12" font-weight="bold">A</text>
>   <text x="382" y="42" fill="currentColor" font-size="12" font-weight="bold">B</text>
>   <text x="330" y="173" fill="currentColor" font-size="12" font-weight="bold" text-anchor="middle">C</text>
>   <text x="330" y="204" fill="#60a5fa" font-size="12" font-weight="bold" text-anchor="middle">2. A ∩ (B ∪ C)</text>
>   <rect x="446" y="10" width="208" height="170" rx="8" fill="#a855f7" fill-opacity="0.38" mask="url(#bw4-m3)" />
>   <rect x="446" y="10" width="208" height="170" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1.5" />
>   <circle cx="528" cy="78" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <circle cx="572" cy="78" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <circle cx="550" cy="116" r="44" fill="none" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.5" />
>   <text x="492" y="42" fill="currentColor" font-size="12" font-weight="bold">A</text>
>   <text x="602" y="42" fill="currentColor" font-size="12" font-weight="bold">B</text>
>   <text x="550" y="173" fill="currentColor" font-size="12" font-weight="bold" text-anchor="middle">C</text>
>   <text x="550" y="204" fill="#c084fc" font-size="12" font-weight="bold" text-anchor="middle">3. (A ∪ B ∪ C)'</text>
> </svg>
>
> - **1. $(A \cap B) - C$**: Shade **only the upper petal** where $A$ and $B$ overlap, stopping above the central triple-overlap core shared with $C$.
> - **2. $A \cap (B \cup C)$**: Shade **all three inner overlap regions inside $A$** ($A \cap B$ only, $A \cap C$ only, and $A \cap B \cap C$)—leaving only the outer "$A$-only" crescent unshaded.
> - **3. $(A \cup B \cup C)'$**: Shade the **entire rectangular background outside** all three circles.

---

### 📝 Boardwork 5: Solve Counting Problems Using Sets

> [!example] 🧪 Boardwork 5 — 2-Set Inclusion-Exclusion & Minimum Overlap
> - **Problem 1 (Coding Languages)**: Out of $40$ students in a lab, $25$ know Python ($P$), $19$ know Java ($J$), and $8$ know both languages. Find:
>   - (a) How many know Python or Java?
>   - (b) How many know Python only?
>   - (c) How many know neither?
> - **Problem 2 (Minimum Overlap)**: A survey shows $70\%$ of students visited a museum ($M$) and $80\%$ visited a science centre ($S$). At least what percentage of students visited both places?

> [!check]- ✅ Answer & Solution (Boardwork 5)
> **Problem 1:**
> - **(a) Python or Java ($\lvert P \cup J \rvert$)**: Using [[#^formula-pie-2|Inclusion-Exclusion]], $\lvert P \cup J \rvert = 25 + 19 - 8 = \mathbf{36}$ students.
> - **(b) Python only ($\lvert P - J \rvert$)**: Using [[#^formula-diff-card|Set Difference]], $\lvert P - J \rvert = 25 - 8 = \mathbf{17}$ students.
> - **(c) Neither ($\lvert (P \cup J)' \rvert$)**: $\lvert U \rvert - \lvert P \cup J \rvert = 40 - 36 = \mathbf{4}$ students.
>
> **Problem 2:**
> - Because the total combined percentage cannot exceed $100\%$ ($\lvert M \cup S \rvert \le 100\%$), rearrange using the [[#^rule-min-overlap|Minimum Overlap Inequality]]:
>   $$\lvert M \cap S \rvert = \lvert M \rvert + \lvert S \rvert - \lvert M \cup S \rvert \ge 70\% + 80\% - 100\% = \mathbf{50\%}$$
> - At least **$50\%$** of students visited both places.

---

### 📝 Seatwork 6: Three-Set Cardinality & Venn Application

> [!example] 🧪 Seatwork 6 — 3-Circle Venn Region Decomposition
> A lunch survey of $100$ students recorded dessert choices: $45$ ate ice cream ($I$), $38$ ate cake ($C$), and $30$ ate fruit ($F$). Furthermore, $15$ ate $I \cap C$, $12$ ate $I \cap F$, $10$ ate $C \cap F$, and $5$ ate all three ($I \cap C \cap F$).
> 1. Draw a $3$-circle Venn diagram and label the count in each of the $8$ regions.
> 2. How many students ate **only ice cream**?
> 3. How many students **skipped dessert completely**?

> [!check]- ✅ Answer & Solution (Seatwork 6)
> **Step 1 — Work Inside-Out to Fill All 8 Regions:**
> - **All three ($I \cap C \cap F$)**: **$5$**
> - **$I \cap C$ only**: $15 - 5 = \mathbf{10}$
> - **$I \cap F$ only**: $12 - 5 = \mathbf{7}$
> - **$C \cap F$ only**: $10 - 5 = \mathbf{5}$
> - **Ice cream ($I$) only**: $45 - (10 + 7 + 5) = \mathbf{23}$
> - **Cake ($C$) only**: $38 - (10 + 5 + 5) = \mathbf{18}$
> - **Fruit ($F$) only**: $30 - (7 + 5 + 5) = \mathbf{13}$
> - **Outside / Skipped dessert ($(I \cup C \cup F)'$)**: $100 - (23 + 18 + 13 + 10 + 7 + 5 + 5) = 100 - 81 = \mathbf{19}$
>
> <svg viewBox="0 0 380 260" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 80%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
>   <rect x="6" y="6" width="368" height="248" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="2" />
>   <text x="20" y="28" fill="currentColor" opacity="0.75" font-size="13" font-weight="bold">U = 100</text>
>   <circle cx="155" cy="105" r="64" fill="#3b82f6" fill-opacity="0.14" stroke="#60a5fa" stroke-width="2" />
>   <circle cx="225" cy="105" r="64" fill="#10b981" fill-opacity="0.14" stroke="#34d399" stroke-width="2" />
>   <circle cx="190" cy="165" r="64" fill="#f59e0b" fill-opacity="0.14" stroke="#fbbf24" stroke-width="2" />
>   <text x="88" y="54" fill="#60a5fa" font-size="13" font-weight="bold">I (45)</text>
>   <text x="260" y="54" fill="#34d399" font-size="13" font-weight="bold">C (38)</text>
>   <text x="190" y="244" fill="#fbbf24" font-size="13" font-weight="bold" text-anchor="middle">F (30)</text>
>   <text x="130" y="96" fill="currentColor" font-size="14" font-weight="bold" text-anchor="middle">23</text>
>   <text x="250" y="96" fill="currentColor" font-size="14" font-weight="bold" text-anchor="middle">18</text>
>   <text x="190" y="198" fill="currentColor" font-size="14" font-weight="bold" text-anchor="middle">13</text>
>   <text x="190" y="90" fill="currentColor" font-size="13" font-weight="bold" text-anchor="middle">10</text>
>   <text x="155" y="142" fill="currentColor" font-size="13" font-weight="bold" text-anchor="middle">7</text>
>   <text x="225" y="142" fill="currentColor" font-size="13" font-weight="bold" text-anchor="middle">5</text>
>   <text x="190" y="128" fill="#f87171" font-size="15" font-weight="bold" text-anchor="middle">5</text>
>   <text x="315" y="236" fill="currentColor" opacity="0.85" font-size="13" font-weight="bold">Out: 19</text>
> </svg>
>
> **Final Answers:**
> 1. All $8$ region counts are labeled above (summing to $100$).
> 2. Students who ate only ice cream: **$23$** students.
> 3. Students who skipped dessert completely: **$19$** students *(verified via [[#^formula-pie-3|3-set PIE]]: $45 + 38 + 30 - 15 - 12 - 10 + 5 = 81$ ate dessert; $100 - 81 = 19$)*.

---

### 📝 Boardwork 7: Perform Matrix Operations

> [!example] 🧪 Boardwork 7 — Matrix Addition, Scalar Linear Combinations & Products
> Given matrices $A = \begin{bmatrix} 3 & 1 \\ 0 & 2 \end{bmatrix}$, $B = \begin{bmatrix} 4 & -1 \\ 2 & 5 \end{bmatrix}$, and $C = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 4 \end{bmatrix}$:
> 1. Compute $A + B$ and $2A - B$.
> 2. Compute the products $AB$ and $BA$. Are they equal?
> 3. Compute the $2 \times 3$ product $AC$.

> [!check]- ✅ Answer & Solution (Boardwork 7)
> 1. **[[#^def-matrix-add|Matrix Addition]] & Linear Combination:**
>    $$A + B = \begin{bmatrix} 3+4 & 1+(-1) \\ 0+2 & 2+5 \end{bmatrix} = \mathbf{\begin{bmatrix} 7 & 0 \\ 2 & 7 \end{bmatrix}}$$
>    $$2A - B = \begin{bmatrix} 6 & 2 \\ 0 & 4 \end{bmatrix} - \begin{bmatrix} 4 & -1 \\ 2 & 5 \end{bmatrix} = \mathbf{\begin{bmatrix} 2 & 3 \\ -2 & -1 \end{bmatrix}}$$
> 2. **[[#^def-matrix-mult|Products]] $AB$ vs. $BA$:**
>    $$AB = \begin{bmatrix} 3(4)+1(2) & 3(-1)+1(5) \\ 0(4)+2(2) & 0(-1)+2(5) \end{bmatrix} = \mathbf{\begin{bmatrix} 14 & 2 \\ 4 & 10 \end{bmatrix}}$$
>    $$BA = \begin{bmatrix} 4(3)+(-1)(0) & 4(1)+(-1)(2) \\ 2(3)+5(0) & 2(1)+5(2) \end{bmatrix} = \mathbf{\begin{bmatrix} 12 & 2 \\ 6 & 12 \end{bmatrix}}$$
>    - **Are they equal?** **No**, $AB \neq BA$ (matrix multiplication is non-commutative).
> 3. **$2 \times 3$ Product $AC$:**
>    $$AC = \begin{bmatrix} 3(1)+1(3) & 3(2)+1(1) & 3(0)+1(4) \\ 0(1)+2(3) & 0(2)+2(1) & 0(0)+2(4) \end{bmatrix} = \mathbf{\begin{bmatrix} 6 & 7 & 4 \\ 6 & 2 & 8 \end{bmatrix}}$$

---

### 📝 Boardwork 8: Build a Binary Set-Membership Matrix

> [!example] 🧪 Boardwork 8 — Bitwise Set Operations
> Let $U = \{1, 2, 3, 4, 5\}$, $A = \{1, 3, 5\}$, and $B = \{2, 3, 4\}$.
> 1. Fill in $1$ (in set) or $0$ (not in set) for Row $A$ and Row $B$.
> 2. Write the binary row for $A \cup B$ using entrywise **OR**.
> 3. Write the binary row for $A \cap B$ using entrywise **AND**.

> [!check]- ✅ Answer & Solution (Boardwork 8)
> Using the [[#^def-boolean-matrix|Zero-One Set-Membership Matrix]] representation:
>
> | Set \ Element | $1$ | $2$ | $3$ | $4$ | $5$ | Corresponding Set |
> | :--- | :-: | :-: | :-: | :-: | :-: | :--- |
> | **Row $A$** | **$1$** | **$0$** | **$1$** | **$0$** | **$1$** | $\{1, 3, 5\}$ |
> | **Row $B$** | **$0$** | **$1$** | **$1$** | **$1$** | **$0$** | $\{2, 3, 4\}$ |
> | **$A \cup B$ (OR)** | **$1$** | **$1$** | **$1$** | **$1$** | **$1$** | $\{1, 2, 3, 4, 5\} = U$ |
> | **$A \cap B$ (AND)** | **$0$** | **$0$** | **$1$** | **$0$** | **$0$** | $\{3\}$ |

---

### 📝 Seatwork 9: School Club Database Queries

> [!example] 🧪 Seatwork 9 — Set-Theoretic Database Queries
> Given club records:
> - **Robotics**: $\{\text{Maya (11)}, \text{Noah (12)}\}$ | **Drama**: $\{\text{Liam (10)}, \text{Maya (11)}\}$ | **Chess**: $\{\text{Chloe (11)}\}$
>
> Find the result set for each query:
> 1. $\text{Robotics} \cap \text{Drama}$ *(students in both clubs)*
> 2. $(\text{Robotics} \cup \text{Chess}) - \text{Drama}$
> 3. Students in Grade 11 who are **NOT** in Robotics

> [!check]- ✅ Answer & Solution (Seatwork 9)
> 1. $\text{Robotics} \cap \text{Drama} = \mathbf{\{\text{Maya}\}}$
> 2. $(\text{Robotics} \cup \text{Chess}) - \text{Drama} = \{\text{Maya}, \text{Noah}, \text{Chloe}\} - \{\text{Liam}, \text{Maya}\} = \mathbf{\{\text{Noah}, \text{Chloe}\}}$
> 3. $\text{Grade 11} - \text{Robotics} = \{\text{Maya}, \text{Chloe}\} - \{\text{Maya}, \text{Noah}\} = \mathbf{\{\text{Chloe}\}}$

---

### 📝 Boardwork 10: Build a Music Recommendation Score

> [!example] 🧪 Boardwork 10 — Jaccard Similarity & Collaborative Filtering
> Given listener song sets:
> - $\text{Alex} = \{S1, S2, S3, S4, S5\}$
> - $\text{Sam} = \{S3, S4, S5, S6, S7\}$
> - $\text{Taylor} = \{S1, S5, S8\}$
>
> 1. Compute [[#^formula-jaccard|Jaccard Similarity]] $J(\text{Alex}, \text{Sam})$ and $J(\text{Alex}, \text{Taylor})$.
> 2. Which listener is a closer match to Alex?
> 3. Using set difference, which songs should the AI recommend to Alex from that closer match?

> [!check]- ✅ Answer & Solution (Boardwork 10)
> 1. **[[#^formula-jaccard|Jaccard Similarity]] Scores:**
>    - **Alex & Sam**: $\text{Alex} \cap \text{Sam} = \{S3, S4, S5\}$ (size $3$); $\text{Alex} \cup \text{Sam} = \{S1, S2, S3, S4, S5, S6, S7\}$ (size $7$).
>      $$J(\text{Alex}, \text{Sam}) = \frac{3}{7} \approx \mathbf{42.9\%}$$
>    - **Alex & Taylor**: $\text{Alex} \cap \text{Taylor} = \{S1, S5\}$ (size $2$); $\text{Alex} \cup \text{Taylor} = \{S1, S2, S3, S4, S5, S8\}$ (size $6$).
>      $$J(\text{Alex}, \text{Taylor}) = \frac{2}{6} = \frac{1}{3} \approx \mathbf{33.3\%}$$
> 2. **Closer Match**: **Sam** ($\frac{3}{7} > \frac{1}{3}$).
> 3. **Recommended Songs**: $\text{Sam} - \text{Alex} = \mathbf{\{S6, S7\}}$.

---

### 📝 Seatwork 11: Computer Vision (IoU) Accuracy

> [!example] 🧪 Seatwork 11 — Object Detection Bounding Box Audit
> Suppose Actual Pedestrian box $\lvert A \rvert = 150$ grid squares, AI Prediction box $\lvert P \rvert = 170$ grid squares, and their overlap $\lvert A \cap P \rvert = 90$ grid squares.
> 1. Find the total combined area $\lvert A \cup P \rvert$.
> 2. Compute [[#^formula-iou|Intersection over Union]]: $\text{IoU} = \frac{\lvert A \cap P \rvert}{\lvert A \cup P \rvert}$.
> 3. If the safety threshold requires $\text{IoU} \ge 0.50$, does this detection pass?

> [!check]- ✅ Answer & Solution (Seatwork 11)
> <svg viewBox="0 0 640 195" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 80%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
>   <rect x="6" y="6" width="628" height="183" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
>   <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">INTERSECTION OVER UNION (IoU) BOUNDING BOX AUDIT</text>
>   <rect x="44" y="46" width="160" height="106" rx="4" fill="#14b8a6" fill-opacity="0.22" stroke="#2dd4bf" stroke-width="2" />
>   <text x="108" y="68" fill="#2dd4bf" font-size="11.5" font-weight="bold" text-anchor="middle">Actual Box (A)</text>
>   <text x="108" y="84" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">|A| = 150</text>
>   <rect x="134" y="82" width="176" height="94" rx="4" fill="#f59e0b" fill-opacity="0.22" stroke="#fbbf24" stroke-width="2" />
>   <text x="256" y="142" fill="#fbbf24" font-size="11.5" font-weight="bold" text-anchor="middle">Predicted (P)</text>
>   <text x="256" y="158" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">|P| = 170</text>
>   <rect x="134" y="82" width="70" height="70" fill="#10b981" fill-opacity="0.32" stroke="#34d399" stroke-width="1.8" stroke-dasharray="3 2" />
>   <text x="169" y="114" fill="#34d399" font-size="11.5" font-weight="bold" text-anchor="middle">|A ∩ P|</text>
>   <text x="169" y="129" fill="currentColor" font-size="11" font-weight="bold" text-anchor="middle">= 90</text>
>   <rect x="342" y="46" width="278" height="130" rx="8" fill="#3b82f6" fill-opacity="0.08" stroke="#60a5fa" stroke-width="1.5" />
>   <text x="481" y="72" fill="#60a5fa" font-size="12" font-weight="bold" text-anchor="middle">Combined Union Area |A ∪ P|</text>
>   <text x="481" y="92" fill="currentColor" font-size="11.5" text-anchor="middle">150 + 170 − 90 = 230 grid squares</text>
>   <line x1="362" y1="106" x2="600" y2="106" stroke="currentColor" stroke-opacity="0.25" stroke-width="1.2" />
>   <text x="481" y="130" fill="#fbbf24" font-size="13" font-weight="bold" text-anchor="middle">IoU = 90 / 230 ≈ 0.391 (39.1%)</text>
>   <text x="481" y="154" fill="#f87171" font-size="11.5" font-weight="bold" text-anchor="middle">Fails Safety Threshold (0.391 &lt; 0.50)</text>
> </svg>
>
> 1. **Combined Area**: $\lvert A \cup P \rvert = 150 + 170 - 90 = \mathbf{230}$ grid squares (by [[#^formula-pie-2|PIE]]).
> 2. **[[#^formula-iou|IoU]] Score**: $\text{IoU} = \frac{90}{230} = \frac{9}{23} \approx \mathbf{0.391}$ ($39.1\%$).
> 3. **Safety Pass Check**: **No, it fails** ($0.391 < 0.50$).

---

### 📝 Boardwork 12: Final Synthesis Challenge — AI Dataset Audit & Matrix Check

> [!example] 🧪 Boardwork 12 — Train/Validation Data Leakage Audit
> An image dataset $U = \{\text{img1}, \text{img2}, \text{img3}, \text{img4}, \text{img5}, \text{img6}\}$ is split into Training set $T = \{\text{img1}, \text{img2}, \text{img3}, \text{img4}\}$ and Validation set $V = \{\text{img4}, \text{img5}, \text{img6}\}$.
> 1. Find the [[#^def-data-leakage|data leakage]] set $T \cap V$.
> 2. Write the $2 \times 6$ [[#^def-boolean-matrix|binary membership matrix]] for $T$ and $V$.
> 3. Find $(T \cup V)'$ to check if any image was left out.

> [!check]- ✅ Answer & Solution (Boardwork 12)
> 1. **[[#^def-data-leakage|Data Leakage]] Set**: $T \cap V = \mathbf{\{\text{img4}\}}$ *(the split is invalid because `img4` appears in both sets, leaking validation data into training)*.
> 2. **$2 \times 6$ [[#^def-boolean-matrix|Binary Membership Matrix]]** (columns ordered $\text{img1}$ through $\text{img6}$):
>    $$\begin{bmatrix} 1 & 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 & 1 \end{bmatrix}$$
> 3. **Unassigned Images Check**: $T \cup V = U$, so $(T \cup V)' = \mathbf{\emptyset}$ *(zero images were left out)*.