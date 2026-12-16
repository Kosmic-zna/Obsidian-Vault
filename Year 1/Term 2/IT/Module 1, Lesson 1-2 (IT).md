# 📘 IT101-2: Computer Programming Concepts 2 — Comprehensive Study Reviewer


---

## 1. 📅 Date and Time (`datetime` module)

> [!important] 💡 Core Rule: Not a Built-In Primitive
> Dates and times in Python are **not** built-in data types like `int` or `str`. You must ==explicitly `import datetime`== (or import specific classes via `from datetime import datetime, date, time, timedelta`) before instantiating temporal objects.

### 🕰️ Core Classes Overview

| Class | Purpose | Constructor & Mandatory Arguments | Key Attributes & Methods |
| :--- | :--- | :--- | :--- |
| **`date`** | Represents an idealized calendar date (Gregorian) | `date(year, month, day)` *(all 3 required)* | `.year`, `.month`, `.day`, `.today()`, `.fromtimestamp(ts)` |
| **`time`** | Represents local wall-clock time independent of any day | `time(hour=0, minute=0, second=0, microsecond=0)` | `.hour`, `.minute`, `.second`, `.microsecond` |
| **`datetime`** | Combines both `date` and `time` into one object | `datetime(year, month, day, ...)` *(y, m, d mandatory)* | `.now()`, `.timestamp()`, plus all `date` & `time` attributes |
| **`timedelta`** | Represents a duration or difference between two dates/times | `timedelta(days=0, seconds=0, ...)` or `date1 - date2` | `.total_seconds()`, supports `+`, `-`, `*`, `/` arithmetic |

^ref-datetime-classes

### 🔄 Formatting & Parsing (`strftime` vs. `strptime`)

* ⤷ **`strftime(format)` — Object $\rightarrow$ String ("String Format Time")**: Available on `date`, `datetime`, and `time` instances; formats a temporal object into a human-readable `str`. ^def-strftime
* ⤷ **`strptime(date_string, format)` — String $\rightarrow$ Object ("String Parse Time")**: Class method on `datetime` only; parses a raw `str` into a structured `datetime` object using a matching format template. ^def-strptime

<svg viewBox="0 0 640 165" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 98%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="153" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">PYTHON TEMPORAL CONVERSION PIPELINE: strftime() VS. strptime()</text>
  <rect x="24" y="54" width="168" height="72" rx="8" fill="#3b82f6" fill-opacity="0.14" stroke="#60a5fa" stroke-width="1.8" />
  <text x="108" y="84" fill="#60a5fa" font-size="13.5" font-weight="bold" text-anchor="middle">datetime Object</text>
  <text x="108" y="104" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">datetime(2026, 6, 21)</text>
  <path d="M 200 72 L 436 72" fill="none" stroke="#34d399" stroke-width="2.2" />
  <polygon points="436,72 428,67 428,77" fill="#34d399" />
  <text x="318" y="63" fill="#34d399" font-size="12" font-weight="bold" text-anchor="middle">obj.strftime("%d %B, %Y") → Format</text>
  <path d="M 436 108 L 200 108" fill="none" stroke="#fbbf24" stroke-width="2.2" />
  <polygon points="200,108 208,103 208,113" fill="#fbbf24" />
  <text x="318" y="128" fill="#fbbf24" font-size="12" font-weight="bold" text-anchor="middle">datetime.strptime(s, fmt) → Parse</text>
  <rect x="444" y="54" width="172" height="72" rx="8" fill="#a855f7" fill-opacity="0.14" stroke="#c084fc" stroke-width="1.8" />
  <text x="530" y="84" fill="#c084fc" font-size="13.5" font-weight="bold" text-anchor="middle">Formatted String</text>
  <text x="530" y="104" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">"21 June, 2026"</text>
</svg>

*Bidirectional conversion between structured Python `datetime` objects and raw strings via `strftime()` and `strptime()`.*

#### 🏷️ Common Format Directives

| Code | Meaning | Example | Code | Meaning | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`%Y`** | 4-digit Year | `2026` | **`%H`** | Hour (24-hour clock) | `00` – `23` |
| **`%m`** | 2-digit Month (zero-padded) | `01` – `12` | **`%M`** | Minute (zero-padded) | `00` – `59` |
| **`%B`** | Full Month Name | `June` | **`%S`** | Second (zero-padded) | `00` – `59` |
| **`%d`** | 2-digit Day of Month | `01` – `31` | | | |

```python
from datetime import datetime, date, timedelta

# Current local date and time
now = datetime.now()

# Formatting (Object -> String) & Parsing (String -> Object)
formatted = now.strftime("%m/%d/%Y %H:%M:%S")           # e.g., "12/16/2026 10:15:00"
parsed = datetime.strptime("21 June, 2018", "%d %B, %Y")  # datetime(2018, 6, 21, 0, 0)

# Timedelta duration arithmetic
diff = date(2018, 7, 12) - date(2017, 12, 23)             # timedelta(days=201)
secs = timedelta(days=1).total_seconds()                  # 86400.0
```

> [!warning] ⚠️ Exam Trap — `strptime()` Format Mismatch
> Passing a string to `datetime.strptime()` whose punctuation, spacing, or month format does not match the format string raises a **`ValueError`** (e.g., using `%m` for `"June"` instead of `%B`).

---

## 2. 📖 Dictionaries (`dict`)

### 🔑 Core Architecture & Constraints

* ⤷ **Dictionary (`dict`)**: An ==ordered== *(guaranteed insertion order in Python 3.7+)* and ==mutable== associative mapping of `key: value` pairs enclosed in curly braces `{}`. ^def-dict
  * ↳ **Keys**: Must be ==unique== and ==immutable (hashable)== (`str`, `int`, `float`, `tuple` of immutables). Using a mutable object like a `list` as a key raises **`TypeError: unhashable type: 'list'`**.
  * ↳ **Values**: Can be **duplicated** and can hold **any data type** (including lists, sets, or nested dictionaries).

### 🛠️ Accessing, Modifying & Removing Elements

| Operation | Syntax / Method | Behavior & Return Value | Missing Key Behavior |
| :--- | :--- | :--- | :--- |
| **Bracket Access** | `d[key]` | Returns the value mapped to `key` | Raises **`KeyError`** |
| **Safe Access** | `d.get(key[, default])` | Returns the value mapped to `key` | Returns **`None`** *(or `default`)* |
| **Add / Update** | `d[key] = val` | Overwrites value if `key` exists; inserts new pair if absent | Creates new `key: val` pair |
| **Remove by Key** | `d.pop(key[, default])` | Removes `key` and **returns its value** | Raises **`KeyError`** *(unless `default` given)* |
| **Remove Last Pair** | `d.popitem()` | Removes and returns the last `(key, value)` **tuple** | Raises **`KeyError`** if empty |
| **Delete** | `del d[key]` / `del d` | Deletes a single pair OR deletes the entire dict variable | Raises **`KeyError`** / **`NameError`** |
| **Empty Dict** | `d.clear()` | Removes all pairs in-place, leaving `{}` | *N/A* |

^ref-dict-operations

### ⚙️ Essential Dictionary Methods & Iteration

* ⤷ **Dynamic View Objects**: Reflect live changes to the underlying dictionary:
  * ↳ `d.keys()` — Returns a view of all keys.
  * ↳ `d.values()` — Returns a view of all values.
  * ↳ `d.items()` — Returns a view of `(key, value)` tuple pairs.
* ⤷ **Utility Methods**:
  * ↳ `d.copy()` — Returns a shallow copy of the dictionary.
  * ↳ `dict.fromkeys(seq[, v])` — Builds a new dictionary with keys from `seq` and every value initialized to `v` *(defaults to `None`)*.
  * ↳ `d.setdefault(key[, default])` — Returns existing value if `key` is present; otherwise ==inserts `key: default` into `d`== and returns `default` *(unlike `.get()`, which never mutates the dict)*.
  * ↳ `d.update([other])` — Merges `key: value` pairs from `other` into `d`, overwriting duplicate keys.
* ⤷ **Membership & Built-ins**:
  * ↳ `key in d` and `for k in d:` always inspect **keys only**, never values.
  * ↳ Supports `len(d)`, `sorted(d)` *(returns sorted list of keys)*, `all(d)`, and `any(d)`.

---

## 3. 📋 Lists (`list`)

### 📐 Core Architecture & Indexing

* ⤷ **List (`list`)**: An ==ordered== and ==mutable== dynamic array enclosed in square brackets `[]` capable of storing heterogeneous data types and arbitrarily nested sublists. ^def-list
  * ↳ **Positive Indexing**: Starts at `0` (first element) up to $n - 1$ (last element).
  * ↳ **Negative Indexing**: Starts at `-1` (last element), `-2` (second from last), down to $-n$.
  * ↳ **Slicing (`my_list[start:end]`)**: Extracts a shallow sublist from `start` up to ==$\text{end} - 1$== (`end` is exclusive).
  * ↳ **Nested Indexing**: Chained brackets `n_list[1][3]` access index `3` inside the sublist at index `1`.

> [!warning] ⚠️ Exam Trap — List Index Errors
> * Passing a floating-point index such as `my_list[4.0]` raises a **`TypeError`** *(list indices must be integers or slices)*.
> * Reading or assigning past the end of a list raises an **`IndexError`**.

### ➕ Adding & Combining: `.append()` vs. `.extend()` vs. `.insert()`

<svg viewBox="0 0 640 195" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 98%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="183" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">LIST MUTATION COMPARISON: odd = [1, 3, 5] WITH [7, 9]</text>
  <rect x="20" y="44" width="290" height="130" rx="8" fill="#3b82f6" fill-opacity="0.1" stroke="#60a5fa" stroke-width="1.6" />
  <text x="165" y="66" fill="#60a5fa" font-size="13" font-weight="bold" text-anchor="middle">odd.append([7, 9]) → Nested Element</text>
  <text x="165" y="96" fill="currentColor" font-family="monospace" font-size="15" font-weight="bold" text-anchor="middle">[1, 3, 5, <tspan fill="#f87171">[7, 9]</tspan>]</text>
  <text x="165" y="124" fill="currentColor" opacity="0.8" font-size="11.5" text-anchor="middle">Treats [7, 9] as ONE single item</text>
  <text x="165" y="148" fill="#fbbf24" font-size="12" font-weight="bold" text-anchor="middle">len(odd) becomes 4</text>
  <rect x="330" y="44" width="290" height="130" rx="8" fill="#10b981" fill-opacity="0.1" stroke="#34d399" stroke-width="1.6" />
  <text x="475" y="66" fill="#34d399" font-size="13" font-weight="bold" text-anchor="middle">odd.extend([7, 9]) → Unpacked Elements</text>
  <text x="475" y="96" fill="currentColor" font-family="monospace" font-size="15" font-weight="bold" text-anchor="middle">[1, 3, 5, <tspan fill="#34d399">7, 9</tspan>]</text>
  <text x="475" y="124" fill="currentColor" opacity="0.8" font-size="11.5" text-anchor="middle">Iterates and appends each element</text>
  <text x="475" y="148" fill="#34d399" font-size="12" font-weight="bold" text-anchor="middle">len(odd) becomes 5</text>
</svg>

*Structural difference between appending a list as a single nested element versus extending a list by unpacking an iterable.*

| Method / Operator | What It Does | Example (`odd = [1, 3, 5]`) | Result |
| :--- | :--- | :--- | :--- |
| **`.append(x)`** | Appends `x` as a **single element** at the end *(even if `x` is a list)* | `odd.append([7, 9])` | `[1, 3, 5, [7, 9]]` |
| **`.extend(iter)`** | Unpacks and appends **each item** of an iterable to the end | `odd.extend([7, 9])` | `[1, 3, 5, 7, 9]` |
| **`.insert(i, x)`** | Inserts a single element `x` at index `i`, shifting items right | `odd.insert(1, 2)` | `[1, 2, 3, 5]` |
| **`+` (Concat)** | Combines two lists into a **brand-new list** | `odd + [7, 9]` | `[1, 3, 5, 7, 9]` |
| **`*` (Repeat)** | Repeats list elements $n$ times into a **brand-new list** | `["re"] * 3` | `['re', 're', 're']` |

^ref-list-add-methods

### ➖ Removing Elements & In-Place Utilities

* ⤷ **Removal Operations**:
  * ↳ `.remove(x)` — Removes the **first occurrence by value**; raises **`ValueError`** if `x` is missing; returns `None`.
  * ↳ `.pop([i])` — Removes **by index** and **returns the removed item**; defaults to the **last element (`-1`)** if no index is supplied.
  * ↳ `del list[i]` / `del list[a:b]` — Deletes an element or slice by index without returning a value (`del list` deletes the variable binding).
  * ↳ `.clear()` — Empties the list in-place to `[]`.
* ⤷ **Search, Ordering & Copy Methods**:
  * ↳ `.index(x)` — Returns the index of the first item equal to `x` *(raises `ValueError` if absent)*.
  * ↳ `.count(x)` — Returns the total count of `x` in the list.
  * ↳ `.sort()` & `.reverse()` — Mutate the list **in-place** and ==return `None`== *(never write `x = x.sort()`)*.
  * ↳ `.copy()` — Returns a shallow copy of the list.

---

## 4. ⭕ Sets (`set`)

### 🧩 Core Architecture & Uniqueness

* ⤷ **Set (`set`)**: An ==unordered== collection of ==unique== and ==immutable (hashable)== elements enclosed in curly braces `{}`. While individual elements cannot be mutated in-place, the set container itself is **mutable**. ^def-set

> [!warning] ⚠️ Exam Trap — Empty Set vs. Empty Dictionary
> * Writing `x = {}` creates an **empty dictionary** (`<class 'dict'>`), **not** an empty set.
> * You ==must call `set()`== to instantiate an empty set (`<class 'set'>`).

### 🛠️ Adding & Removing Set Elements

* ⤷ **No Indexing or Slicing**: Because sets are unordered hash tables, `s[0]` raises **`TypeError: 'set' object is not subscriptable`**. Access items via `for` loops or `in` membership tests.
* ⤷ **Insertion**:
  * ↳ `.add(x)` — Inserts a **single** immutable element.
  * ↳ `.update(iterable)` — Inserts **multiple** elements from any iterable (lists, tuples, strings, sets), silently discarding duplicates.
* ⤷ **Deletion (`.remove()` vs. `.discard()`)**:
  * ↳ `.remove(x)` — Removes `x`, but ==raises `KeyError`== if `x` is not in the set.
  * ↳ `.discard(x)` — Removes `x` if present, and ==does NOT raise an error== if `x` is missing.
  * ↳ `.pop()` — Removes and returns an **arbitrary** element *(raises `KeyError` if the set is empty)*.
  * ↳ `.clear()` / `del s` — `.clear()` empties the set to `set()`; `del s` deletes the variable completely.

### 🧮 Mathematical Set Operations

<svg viewBox="0 0 640 185" xmlns="http://www.w3.org/2000/svg" style="display: block; width: 98%; max-width: 100%; height: auto; margin: 14px auto; font-family: sans-serif;">
  <rect x="6" y="6" width="628" height="173" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.3" stroke-width="1.5" />
  <text x="20" y="28" fill="currentColor" opacity="0.8" font-size="12" font-weight="bold">PYTHON SET ALGEBRA OPERATORS (A = {1, 2, 3}, B = {3, 4, 5})</text>
  <g transform="translate(20, 44)">
    <rect width="142" height="120" rx="8" fill="#3b82f6" fill-opacity="0.08" stroke="#60a5fa" stroke-width="1.4" />
    <circle cx="56" cy="54" r="24" fill="#3b82f6" fill-opacity="0.35" stroke="#60a5fa" stroke-width="1.5" />
    <circle cx="86" cy="54" r="24" fill="#3b82f6" fill-opacity="0.35" stroke="#60a5fa" stroke-width="1.5" />
    <text x="71" y="96" fill="#60a5fa" font-size="11.5" font-weight="bold" text-anchor="middle">Union: A | B</text>
    <text x="71" y="111" fill="currentColor" font-size="10.5" text-anchor="middle">{1, 2, 3, 4, 5}</text>
  </g>
  <g transform="translate(172, 44)">
    <rect width="142" height="120" rx="8" fill="#10b981" fill-opacity="0.08" stroke="#34d399" stroke-width="1.4" />
    <circle cx="56" cy="54" r="24" fill="none" stroke="#34d399" stroke-width="1.5" />
    <circle cx="86" cy="54" r="24" fill="none" stroke="#34d399" stroke-width="1.5" />
    <ellipse cx="71" cy="54" rx="9" ry="18" fill="#10b981" fill-opacity="0.55" />
    <text x="71" y="96" fill="#34d399" font-size="11.5" font-weight="bold" text-anchor="middle">Intersection: A &amp; B</text>
    <text x="71" y="111" fill="currentColor" font-size="10.5" text-anchor="middle">{3}</text>
  </g>
  <g transform="translate(324, 44)">
    <rect width="142" height="120" rx="8" fill="#f59e0b" fill-opacity="0.08" stroke="#fbbf24" stroke-width="1.4" />
    <circle cx="56" cy="54" r="24" fill="#f59e0b" fill-opacity="0.4" stroke="#fbbf24" stroke-width="1.5" />
    <circle cx="86" cy="54" r="24" fill="#1f2937" fill-opacity="0.65" stroke="#fbbf24" stroke-width="1.5" />
    <text x="71" y="96" fill="#fbbf24" font-size="11.5" font-weight="bold" text-anchor="middle">Difference: A - B</text>
    <text x="71" y="111" fill="currentColor" font-size="10.5" text-anchor="middle">{1, 2}</text>
  </g>
  <g transform="translate(476, 44)">
    <rect width="144" height="120" rx="8" fill="#a855f7" fill-opacity="0.08" stroke="#c084fc" stroke-width="1.4" />
    <circle cx="57" cy="54" r="24" fill="#a855f7" fill-opacity="0.35" stroke="#c084fc" stroke-width="1.5" />
    <circle cx="87" cy="54" r="24" fill="#a855f7" fill-opacity="0.35" stroke="#c084fc" stroke-width="1.5" />
    <ellipse cx="72" cy="54" rx="9" ry="18" fill="#1f2937" fill-opacity="0.85" />
    <text x="72" y="96" fill="#c084fc" font-size="11.5" font-weight="bold" text-anchor="middle">Sym. Diff: A ^ B</text>
    <text x="72" y="111" fill="currentColor" font-size="10.5" text-anchor="middle">{1, 2, 4, 5}</text>
  </g>
</svg>

*Visual Venn comparison of Python's four binary set operators and their resulting element sets.*

| Operation | Operator | Method | Meaning |
| :--- | :--- | :--- | :--- |
| **Union** | `A \| B` | `A.union(B)` | All unique elements present in **either** `A` or `B` |
| **Intersection** | `A & B` | `A.intersection(B)` | Only elements **common** to both `A` and `B` |
| **Difference** | `A - B` | `A.difference(B)` | Elements in **`A` only** (excluding those in `B`) |
| **Symmetric Difference** | `A ^ B` | `A.symmetric_difference(B)` | Elements in `A` or `B`, **excluding** shared overlap |

^ref-set-operations

---

## 5. 🔤 Strings (`str`)

### 🧵 Core Architecture & Immutability

* ⤷ **String (`str`)**: An ==ordered== and ==immutable== sequence of Unicode characters. ^def-str
  * ↳ **Encoding vs. Decoding**: Converting characters into raw bytes is **encoding**; translating bytes back into characters is **decoding** (ASCII & UTF-8/Unicode).
  * ↳ **Delimiters**: Single quotes `'...'`, double quotes `"..."`, or triple quotes `'''...'''` / `"""..."""` (multiline strings & docstrings).
  * ↳ **Strict Immutability**: Attempting to mutate or delete individual characters (`s[0] = 'a'` or `del s[0]`) raises **`TypeError`**. You may only rebind the variable name or delete the entire string with `del s`.
  * ↳ **Concatenation & Repetition**: `+` joins strings; adjacent string literals (even across lines inside parentheses `()`) concatenate implicitly; `*` repeats a string $n$ times.
  * ↳ **Sequence Utilities**: `len(s)` returns character count; `enumerate(s)` yields `(index, character)` pairs.

### 🎨 Escapes, Raw Strings & String Formatting

* ⤷ **Escape Sequences**: Backslash `\` escapes special characters (`\'`, `\"`, `\\`, `\n` newline, `\t` horizontal tab).
* ⤷ **Raw Strings (`r"..."` or `R"..."`)**: Suppresses escape sequence interpretation so backslashes remain literal characters (e.g., `r"C:\new\table"`).
* ⤷ **`.format()` Method**: Replaces `{}` placeholders using positional indices (`"{1} {0}"`), keyword names, alignment specifiers (`<` left, `>` right, `^` center), and numeric precision.
* ⤷ **Old-Style `%` Formatting**: Substitutes C-style format specifiers (`%s` string, `%d` integer, `%.2f` float rounded to 2 decimal places).
* ⤷ **Essential String Methods**: `.lower()`, `.upper()`, `.split([sep])`, `sep.join(iterable)`, `.find(sub)` *(returns first index or **`-1`** if missing, unlike `.index()` which raises `ValueError`)*, and `.replace(old, new)`.

---

## 6. 🔒 Tuples (`tuple`)

### 📦 Packing, Unpacking & The Single-Element Trap

* ⤷ **Tuple (`tuple`)**: An ==ordered== and ==immutable== sequence typically written with parentheses `()`. ^def-tuple
  * ↳ **Tuple Packing**: Constructing a tuple without parentheses using comma-separated values: `t = 3, 4.6, "dog"`.
  * ↳ **Tuple Unpacking**: Assigning tuple elements into individual variables in a single statement: `a, b, c = t` *(variable count must match tuple length or `ValueError` is raised)*.

> [!warning] ⚠️ Exam Trap — Single-Element Tuple Comma Requirement
> Parentheses alone group an expression—they do **not** create a tuple. A ==trailing comma is mandatory== for a 1-element tuple:
> * `x = ("hello")` $\rightarrow$ `<class 'str'>` *(plain string!)*
> * `x = ("hello",)` or `x = "hello",` $\rightarrow$ `<class 'tuple'>`

### 🛡️ Mutability Exception & Tuple Methods

* ⤷ **Top-Level Immutability**: Reassigning or deleting tuple slots (`t[1] = 9` or `del t[1]`) raises **`TypeError`**. You can only reassign the variable or delete the entire tuple (`del t`).
* ⤷ **Nested Mutable Exception**: While a tuple's object references cannot change, if a tuple holds a **mutable container** (such as a `list`), ==the elements inside that inner list CAN be mutated==:
  ```python
  t = (4, 2, 3, [6, 5])
  t[3][0] = 9   # Valid! Mutates inner list -> (4, 2, 3, [9, 5])
  ```
* ⤷ **Operators**: `+` concatenates into a **new tuple**; `*` repeats into a **new tuple**.
* ⤷ **Only Two Tuple Methods Exist**:
  1. **`.count(x)`** — Returns the number of times `x` appears in the tuple.
  2. **`.index(x)`** — Returns the index of the first occurrence of `x` *(raises `ValueError` if missing)*.

---

## 7. ⚡ Master Exam Comparison Cheat Sheet

| Feature / Operation | List `[]` | Tuple `()` | Set `{}` / `set()` | Dictionary `{k: v}` |
| :--- | :--- | :--- | :--- | :--- |
| **Ordered?** | Yes | Yes | **No** | Yes *(by insertion)* |
| **Mutable?** | Yes | **No** *(nested mutables can change)* | Yes *(elements must be immutable)* | Yes *(keys must be immutable)* |
| **Duplicates Allowed?** | Yes | Yes | **No** | Keys: **No** / Values: **Yes** |
| **Indexing / Slicing?** | Yes (`[0]`, `[1:3]`) | Yes (`[0]`, `[1:3]`) | **No** *(Unordered)* | By **Key** only (`d[key]`) |
| **Empty Initialization** | `[]` | `()` | `set()` *(NOT `{}`)* | `{}` |
| **Add 1 Item** | `.append(x)` / `.insert(i, x)` | *N/A (Immutable)* | `.add(x)` | `d[key] = value` |
| **Add Multiple Items** | `.extend(iterable)` | *N/A (Immutable)* | `.update(iterable)` | `.update(other_dict)` |
| **Remove Specific Item** | `.remove(x)` *(by value)* | *N/A (Immutable)* | `.remove(x)` / `.discard(x)` | `.pop(key)` / `del d[key]` |
| **Pop Behavior** | `.pop([i])` *(default: last)* | *N/A (Immutable)* | `.pop()` *(arbitrary)* | `.pop(key)` / `.popitem()` |
| **Clear All Items** | `.clear()` | *N/A (Immutable)* | `.clear()` | `.clear()` |

^ref-master-comparison

---

## 8. 🎯 Practice Problem Bank & Code-Tracing Walkthroughs

### 1️⃣ List Mutation & Return-Value Traps

> [!example] 🧪 Problem 1 — Tracing `.append()`, `.extend()`, and `.sort()`
> **Question**: What does the following Python snippet print?
> ```python
> nums = [10, 20]
> nums.append([30, 40])
> nums.extend([50, 60])
> res = nums.sort()
> print(len(nums), res)
> ```
> * A. `5 [10, 20, 30, 40, 50, 60]`
> * B. `6 None`
> * C. `5 None`
> * D. `TypeError`

> [!check]- ✅ Reveal Answer & Step-by-Step Trace
> **Correct Answer: ==Option D — `TypeError`==**
>
> 1. **`nums.append([30, 40])`**: Appends `[30, 40]` as a single nested list element $\rightarrow$ `nums` becomes `[10, 20, [30, 40]]` (length `3`).
> 2. **`nums.extend([50, 60])`**: Unpacks `50` and `60` individually $\rightarrow$ `nums` becomes `[10, 20, [30, 40], 50, 60]` (length `5`).
> 3. **`nums.sort()`**: Attempts to compare `int` (`20`) with `list` (`[30, 40]`) during sorting, raising **`TypeError: '<' not supported between instances of 'list' and 'int'`**. *(Even if all items were integers, `.sort()` mutates in-place and returns `None`!)*

### 2️⃣ Tuple Immutability vs. Nested Mutability

> [!example] 🧪 Problem 2 — Single-Element Tuples & Nested Lists
> **Question**: Evaluate the output of the code below:
> ```python
> a = ("IT101")
> b = ("IT101", [1, 2])
> b[1][0] = 99
> print(type(a).__name__, b)
> ```
> * A. `tuple ('IT101', [99, 2])`
> * B. `str ('IT101', [99, 2])`
> * C. `str TypeError`
> * D. `tuple TypeError`

> [!check]- ✅ Reveal Answer & Step-by-Step Trace
> **Correct Answer: ==Option B — `str ('IT101', [99, 2])`==**
>
> 1. **`a = ("IT101")`**: Missing a trailing comma, so parentheses act purely as grouping around a string (`type(a).__name__ == 'str'`).
> 2. **`b[1][0] = 99`**: We are **not** reassigning index `1` of tuple `b` (`b[1] = ...` would fail); instead, we are mutating index `0` of the **inner `list`** stored at `b[1]`, which is completely legal in Python.

### 3️⃣ Dictionary Lookups & Key Hashing Rules

> [!example] 🧪 Problem 3 — `.get()` vs. `.setdefault()` & Unhashable Keys
> **Question**: What is the final state of `data` after executing these lines?
> ```python
> data = {"a": 1}
> x = data.get("b", 2)
> y = data.setdefault("c", 3)
> print(x, y, data)
> ```
> * A. `2 3 {'a': 1, 'b': 2, 'c': 3}`
> * B. `2 3 {'a': 1, 'c': 3}`
> * C. `None 3 {'a': 1, 'c': 3}`
> * D. `KeyError`

> [!check]- ✅ Reveal Answer & Step-by-Step Trace
> **Correct Answer: ==Option B — `2 3 {'a': 1, 'c': 3}`==**
>
> 1. **`data.get("b", 2)`**: Returns the fallback `2` without modifying `data`.
> 2. **`data.setdefault("c", 3)`**: Because `"c"` is absent, `.setdefault()` **inserts `'c': 3` into `data`** and returns `3`.

### 4️⃣ Set Initialization & Set Algebra

> [!example] 🧪 Problem 4 — Set Operators & Empty Initializers
> **Question**: What does the following code output?
> ```python
> s1 = {1, 2, 3, 4}
> s2 = {3, 4, 5, 6}
> s1.discard(99)
> print(type({}), sorted(s1 ^ s2))
> ```
> * A. `<class 'set'> [1, 2, 5, 6]`
> * B. `<class 'dict'> [1, 2, 5, 6]`
> * C. `<class 'dict'> [3, 4]`
> * D. `KeyError`

> [!check]- ✅ Reveal Answer & Step-by-Step Trace
> **Correct Answer: ==Option B — `<class 'dict'> [1, 2, 5, 6]`==**
>
> 1. **`s1.discard(99)`**: Safely ignores missing elements (unlike `.remove(99)`, which would raise `KeyError`).
> 2. **`type({})`**: Empty curly braces `{}` always evaluate to **`<class 'dict'>`**.
> 3. **`s1 ^ s2` (Symmetric Difference)**: Returns elements in `s1` or `s2` **excluding** their shared intersection `{3, 4}`, yielding `[1, 2, 5, 6]` once sorted.