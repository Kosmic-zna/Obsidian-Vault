# IT101-2: Computer Programming Concepts 2 (Comprehensive Reviewer)

**Topics:** Python Date & Time, Dictionaries, Lists, Sets, Strings, and Tuples

---

## 1. Date and Time (`datetime` module)

Dates in Python are **not** a data type of their own; you must import the built-in `datetime` module to work with dates and times.

* **Commonly Used Classes:** `date`, `time`, `datetime`, `timedelta`

### `datetime.date` Class
Represents a date (`year`, `month`, `day`).
* **Constructor:** `date(year, month, day)`
* **Getting Current Date:** `datetime.date.today()` returns a `date` object containing the current local date.
* **From Unix Timestamp:** `date.fromtimestamp(timestamp)` converts seconds since January 1, 1970 (UTC) into a `date` object.
* **Attributes:** `.year`, `.month`, `.day`

### `datetime.time` Class
Represents the local time (`hour`, `minute`, `second`, `microsecond`).
* **Constructor:** `time(hour=0, minute=0, second=0, microsecond=0)`
* **Attributes:** `.hour`, `.minute`, `.second`, `.microsecond`

### `datetime.datetime` Class
Contains information from both `date` and `time` objects.
* **Constructor:** `datetime(year, month, day, hour=0, minute=0, second=0, microsecond=0)` — **`year`, `month`, and `day` are mandatory.**
* **Getting Current Date & Time:** `datetime.datetime.now()` returns the current local date and time.
* **Attributes & Methods:** `.year`, `.month`, `.hour`, `.minute`, `.timestamp()`

### `datetime.timedelta` Class
Represents the difference (duration) between two dates or times.
* **Operations:**
  * Subtracting two `date` or `datetime` objects produces a `timedelta` object.
  * You can find the difference between two `timedelta` objects, create negative `timedelta` objects, add them with `+`, or multiply/divide them by integers and floats.
* **`.total_seconds()`:** Method that returns the total number of seconds in a `timedelta` object (e.g., `timedelta(days=1).total_seconds()` $\rightarrow$ `86400.0`).

### Formatting Date and Time
* **`strftime()` (datetime object $\rightarrow$ string):** Defined under `date`, `datetime`, and `time` classes. Creates a formatted string using format codes:
  * `%Y`: Year (`0001` to `9999`)
  * `%m`: Month (`01` to `12`)
  * `%B`: Month full name (e.g., `June`)
  * `%d`: Day (`01` to `31`)
  * `%H`: Hour (`00` to `23`)
  * `%M`: Minute (`00` to `59`)
  * `%S`: Second (`00` to `59`)
* **`strptime()` (string $\rightarrow$ datetime object):** Takes two arguments: `(date_string, format_code)` and parses the string into a `datetime` object.
  * *Example:* `datetime.strptime("21 June, 2018", "%d %B, %Y")`

---

## 2. Dictionaries (`dict`)

An **unordered** (insertion-ordered in modern Python, conceptually unordered in standard curriculum) collection of `key: value` pairs enclosed within curly brackets `{}`.

* **Rules for Keys & Values:**
  * **Keys** must be **unique** and of an **immutable** data type (Strings, Integers, Floats, Tuples). Using a mutable type like a list raises a `TypeError`.
  * **Values** can be repeated and can be of any data type (including nested dictionaries).

### Accessing, Changing & Adding Elements
* `dict[key]`: Returns the value for `key`. Raises a **`KeyError`** if the key is not found.
* `dict.get(key)`: Returns the value for `key`. Returns **`None`** (instead of raising `KeyError`) if the key is not found.
* **Nested Dictionary Access:** Use chained brackets `nested_dict['outer_key']['inner_key']`.
* **Changing / Adding:** Using the assignment operator `dict[key] = value`:
  * If `key` is already present $\rightarrow$ **updates** the existing value.
  * If `key` is not present $\rightarrow$ **adds** a new `key: value` pair.

### Removing Elements
* **`pop(key)`:** Removes the item with the provided `key` and **returns its value**.
* **`popitem()`:** Removes and returns an arbitrary (or last) `(key, value)` item pair as a tuple.
* **`clear()`:** Removes all items at once, leaving an empty dictionary `{}`.
* **`del` keyword:** Removes an individual item (`del dict[key]`) or deletes the entire dictionary (`del dict`, causing a `NameError` if accessed afterward).

### Complete Dictionary Methods & Built-in Functions
* `clear()`: Removes all items from the dictionary.
* `copy()`: Returns a shallow copy of the dictionary.
* `fromkeys(seq[, v])`: Returns a new dictionary with keys from `seq` and value equal to `v` (defaults to `None`).
* `get(key[, d])`: Returns the value of `key`. If `key` does not exist, returns `d` (defaults to `None`).
* `items()`: Returns a new view of the dictionary's items in `(key, value)` format.
* `keys()`: Returns a new view of the dictionary's keys.
* `pop(key[, d])`: Removes the item with `key` and returns its value, or `d` if `key` is not found.
* `popitem()`: Removes and returns an arbitrary item `(key, value)`. Raises `KeyError` if empty.
* `setdefault(key[, d])`: If `key` is in the dictionary, returns its value. If not, inserts `key` with value `d` and returns `d` (defaults to `None`).
* `update([other])`: Updates the dictionary with the `key: value` pairs from `other`, overwriting existing keys.
* `values()`: Returns a new view of the dictionary's values.
* **Membership Test (`in` / `not in`):** Tests whether a **key** is in the dictionary (tests **keys only**, not values).
* **Iteration:** `for k in my_dict:` iterates through each **key** in the dictionary.
* **Built-in Functions:** `len()`, `sorted()`, `all()`, `any()`, `cmp()` (in older Python specs).

---

## 3. Lists (`list`)

An **ordered** and **mutable** (changeable) sequence enclosed in square brackets `[]`.

* **Properties:**
  * Need not be homogeneous (can hold mixed types: integers, floats, strings, etc.).
  * Can contain another list as an item (**nested list**).

### Indexing & Slicing
* **Indexing (`[]`):** Starts at `0` for the first item up to `n - 1`.
  * Index must be an integer; using a float (e.g., `my_list[4.0]`) raises a **`TypeError`**.
  * Accessing an index outside the range raises an **`IndexError`**.
  * **Nested Indexing:** `n_list[1][3]` accesses the 4th item inside the 2nd element.
* **Negative Indexing:** `-1` refers to the last item, `-2` to the second-last item, etc.
* **Slicing (`:`):** `my_list[start:end]` returns items from `start` up to `end - 1`.
  * `my_list[:-5]` (beginning to 5th-from-last), `my_list[5:]` (6th element to end), `my_list[:]` (full copy).

### Adding & Combining (`append` vs `extend` vs `insert`)
* **`append(x)`:** Adds a **single element** to the end of the list. *(Note: If you `append()` a list `[9, 11]` to another list, it adds the entire list as a single nested sublist element!)*
* **`extend(iterable)`:** Adds **all individual elements** of a list/iterable to the end of another list (unpacking them into the list).
* **`insert(i, x)`:** Inserts one item `x` at the defined index `i`.
* **Slice Assignment:** `odd[1:4] = [3, 5, 7]` replaces a range of items in place.
* **`+` Operator (Concatenation):** Combines two lists into a new list.
* **`*` Operator (Repetition):** Repeats a list for a given number of times (e.g., `["re"] * 3` $\rightarrow$ `['re', 're', 're']`).

### Removing Elements (`remove` vs `pop` vs `del` vs `clear`)
* **`remove(x)`:** Removes the **first matched item by value**. Raises an error (`ValueError`) if the element does not exist. Only removes one element at a time (use a loop/iterator to remove a range of values).
* **`pop([i])`:** Removes **and returns** an element at the given index `i`. If no index is specified, **by default it removes and returns the last element**.
* **`del` keyword:** Deletes one item (`del my_list[2]`), a slice of multiple items (`del my_list[1:5]`), or deletes the entire list (`del my_list`).
* **`clear()`:** Empties the entire list, leaving `[]`.

### Complete Python List Methods Summary
| Method | Exact Description |
| :--- | :--- |
| `append(x)` | Add an element to the end of the list |
| `extend(iterable)` | Add all elements of a list to another list |
| `insert(i, x)` | Insert an item at the defined index |
| `remove(x)` | Removes the first matching item (by value) from the list |
| `pop([i])` | Removes and returns an element at the given index (default: last item) |
| `clear()` | Removes all items from the list |
| `index(x)` | Returns the index of the first matched item |
| `count(x)` | Returns the count of the number of items passed as an argument |
| `sort()` | Sort items in a list in ascending order (in-place) |
| `reverse()` | Reverse the order of items in the list (in-place) |
| `copy()` | Returns a shallow copy of the list |

---

## 4. Sets (`set`)

An **unordered** collection of items where every element is **unique** (no duplicates) and **must be immutable**. However, the set itself is **mutable**.

* **Creating Sets:**
  * Placed inside curly braces `{1, 2, 3}` or using the built-in `set()` function.
  * **Important Trap:** Empty curly braces `{}` create an empty **dictionary**, NOT an empty set. Use `set()` to create an empty set.
  * Cannot contain mutable elements like lists, sets, or dictionaries as its items (raises `TypeError`).
* **Accessing Items:**
  * Sets have **no index** (cannot use `my_set[0]`).
  * Access items by looping with a `for` loop or checking membership with the `in` keyword.

### Adding & Removing Set Elements
* **`add(x)`:** Adds a **single** item to a set.
* **`update(iterable)`:** Adds **multiple** items (from lists, tuples, strings, or other sets) to a set. Duplicates are automatically ignored.
* **`remove(x)`:** Removes the specified item `x`. **Raises an error (`KeyError`)** if the item does not exist.
* **`discard(x)`:** Removes the specified item `x`. **Does NOT raise an error** if the item does not exist.
* **`pop()`:** Removes and returns an arbitrary/last item from the set (raises `KeyError` if the set is empty).
* **`clear()`:** Empties the set completely, leaving `set()`.
* **`del` keyword:** Deletes the set variable completely.

### Mathematical Set Operations
| Operation | Operator | Method | Description |
| :--- | :--- | :--- | :--- |
| **Union** | `A | B` | `A.union(B)` | Returns a new set with **all items** from both sets (no duplicates). |
| **Intersection** | `A & B` | `A.intersection(B)` | Returns a new set with **common elements** present in both sets. |
| **Difference** | `A - B` | `A.difference(B)` | Returns elements that are **only in `A`** and not in `B`. |
| **Symmetric Difference** | `A ^ B` | `A.symmetric_difference(B)` | Returns elements in **`A` and `B` except those common in both** (excludes overlap). |

---

## 5. Strings (`str`)

An **ordered** and **immutable** sequence of Unicode characters.

* **Encoding/Decoding:** Conversion of a character to a binary number is **encoding**; the reverse process is **decoding** (ASCII and Unicode).
* **Creation:** Enclosed in single quotes `'...'`, double quotes `"..."`, or triple quotes `'''...'''` (used for multiline strings and docstrings).
* **Indexing & Slicing:**
  * Zero-indexed (`0` to `n - 1`), supports negative indexing (`-1` is the last character) and slicing (`s[1:4]`).
  * Out-of-range index raises **`IndexError`**; non-integer index raises **`TypeError`**.
* **Immutability & Deletion:**
  * Individual characters cannot be changed (`s[0] = 'a'` raises `TypeError`) or deleted (`del s[0]` raises `TypeError`).
  * You can reassign the variable name to a new string or delete the entire string using `del s`.
* **Concatenation & Repetition:**
  * `+` joins strings together. Writing two string literals side-by-side (or across lines inside parentheses `()`) also concatenates them.
  * `*` repeats the string a given number of times.
* **Built-in Sequence Functions:**
  * `len(s)`: Returns the length (number of characters) of the string.
  * `enumerate(s)`: Returns an enumerate object containing `(index, value)` pairs for every character in the string.

### Formatting, Escapes & Common Methods
* **Escape Sequences (`\`):** Used to insert special characters (e.g., `\'`, `\"`, `\\`, `\n` newline, `\t` tab).
* **Raw Strings (`r"..."` or `R"..."`):** Ignores all escape sequences inside the string.
* **`.format()` Method:** Uses `{}` as placeholders/replacement fields. Supports positional arguments (`"{1}, {0}"`), keyword arguments, alignment (`<` left, `>` right, `^` center), and number formatting (binary, hex, floats).
* **Old-style Formatting (`%`):** Uses format specifiers like `%s`, `%d`, `%.2f`.
* **Common String Methods:** `lower()`, `upper()`, `join()`, `split()`, `find()` (returns lowest index of substring, or `-1` if not found), `replace(old, new)`.

---

## 6. Tuples (`tuple`)

An **ordered** and **unchangeable (immutable)** collection written with round brackets `()`.

* **Creation, Packing & Unpacking:**
  * Empty tuple: `my_tuple = ()`
  * Can hold mixed data types and nested mutable/immutable items (e.g., `("mouse", [8, 4, 6], (1, 2, 3))`).
  * **Tuple Packing:** Creating a tuple without parentheses: `my_tuple = 3, 4.6, "dog"`.
  * **Tuple Unpacking:** Assigning tuple items to variables: `a, b, c = my_tuple`.
  * **Single-Element Tuple Trap:** Having one element in parentheses is not enough—you **must include a trailing comma**:
    * `("hello")` $\rightarrow$ `<class 'str'>`
    * `("hello",)` or `"hello",` $\rightarrow$ `<class 'tuple'>`

### Accessing, Changing & Deleting
* **Accessing:** Supports positive indexing (`0`), negative indexing (`-1`), nested indexing (`n_tuple[1][1]`), and slicing (`my_tuple[1:4]`).
* **Mutability Rule:**
  * Tuple elements themselves **cannot be changed** (`my_tuple[1] = 9` raises **`TypeError`**).
  * **Exception:** If an element inside a tuple is itself a **mutable** datatype (like a `list`), its nested items **can** be changed (`my_tuple[3][0] = 9` works!).
  * You can reassign the tuple variable to an entirely new tuple.
* **Operators:** `+` concatenates two tuples into a **new tuple**; `*` repeats elements into a **new tuple**.
* **Deletion:** Individual items cannot be deleted (`del my_tuple[3]` raises `TypeError`), but the entire tuple can be deleted using `del my_tuple`.

### Tuple Methods (Only Two Exist!)
Because tuples are immutable, they only have **two** built-in methods:
1. **`count(x)`:** Returns the number of items equal to `x`.
2. **`index(x)`:** Returns the index of the first item that is equal to `x`.

---

## 7. Quick Exam Comparison Cheat Sheet

| Feature / Method | List `[]` | Tuple `()` | Set `{}` / `set()` | Dictionary `{k: v}` |
| :--- | :--- | :--- | :--- | :--- |
| **Ordered?** | Yes | Yes | No | Yes (keys) |
| **Mutable?** | Yes | No *(nested mutables can change)* | Yes *(elements must be immutable)* | Yes *(keys must be immutable)* |
| **Duplicates?** | Allowed | Allowed | **Not allowed** | Keys: **No** / Values: **Yes** |
| **Empty Syntax** | `[]` | `()` | `set()` *(NOT `{}`)* | `{}` |
| **Add 1 Item** | `.append(x)` / `.insert(i, x)` | *N/A* | `.add(x)` | `d[key] = val` |
| **Add Multiple** | `.extend(iter)` | *N/A* | `.update(iter)` | `.update(other)` |
| **Remove Specific** | `.remove(x)` *(by value)* | *N/A* | `.remove(x)` *(error if missing)*<br>`.discard(x)` *(no error)* | `del d[key]` |
| **Pop Behavior** | `.pop([i])` *(removes & returns at index `i`, default last)* | *N/A* | `.pop()` *(removes & returns arbitrary/last item)* | `.pop(key)` *(removes `key` & returns value)*<br>`.popitem()` *(removes & returns `(k, v)` pair)* |