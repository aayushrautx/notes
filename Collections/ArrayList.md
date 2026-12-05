# ARRAYLIST — COMPLETE DEEP DIVE

**04/12 | Java | Medium-Hard | Fundamentals + Interview**

---

## ✦ WHAT

- Resizable array implementation of List interface
- Backed by `Object[] elementData`
- Maintains insertion order
- Allows duplicates + nulls
- NOT synchronized (not thread-safe)
- Implements: `List`, `RandomAccess`, `Cloneable`, `Serializable`

## ✦ INTERNAL STRUCTURE

```java
ArrayList<String> list = new ArrayList<>();
```

**Under the hood:**

```text
┌──────────────────────────────────────────┐
│  Object[] elementData                    │
│  ┌────┬────┬────┬────┬────┬────┬────┐    │
│  │ "a"│ "b"│ "c"│null│null│null│null│    │
│  └────┴────┴────┴────┴────┴────┴────┘    │
│  index: 0    1    2    3    4    5    6  │
│                                          │
│  size = 3  (actual elements)             │
│  capacity = 7  (array length)            │
│  size ≠ capacity!                        │
└──────────────────────────────────────────┘
```

---

## ✦ DETAIL: CONSTRUCTION

```java
new ArrayList<>()       → empty array (size 0)
                          capacity = 0 initially!
                          first add → grows to 10

new ArrayList<>(20)     → empty array, capacity 20
                          use when you know the size

new ArrayList<>(otherList) → copies elements
                             capacity = otherList.size()
```

**⚠ DEFAULT CAPACITY MYTH:**

- People say "default capacity is 10"
- TRUTH: Java 8+ uses EMPTY array initially
- First add triggers grow to 10
- Before Java 8: immediately allocated 10

---

## ✦ DETAIL: HOW add() WORKS

`list.add("x")`:

1. Check if `size + 1 > elementData.length`
2. If YES → `grow()`

   ```java
   newCapacity = oldCapacity + (oldCapacity >> 1)
   ```

   - i.e., grow by 50%
   - (10 → 15 → 22 → 33 → 49 → 73 → ...)

3. `Arrays.copyOf(elementData, newCapacity)`

   - `System.arraycopy` (native, fast)
   - Copies ALL elements to new bigger array
   - Old array → garbage collected

4. `elementData[size] = "x"`
5. `size++`

**Time Complexity:**

- `add(end)` → O(1) amortized (occasional O(n) for resize)
- `add(index)` → O(n) (must shift elements right)

**Insertion diagram:**

```text
┌────┬────┬────┬────┬────┐
│ a  │ b  │ c  │ d  │    │   add(1, "X")
└────┴────┴────┴────┴────┘
       ↓ shift right
┌────┬────┬────┬────┬────┐
│ a  │ X  │ b  │ c  │ d  │
└────┴────┴────┴────┴────┘
```

---

## ✦ DETAIL: HOW get() WORKS

`list.get(2)`:

1. `rangeCheck(2)` — is 2 < size?
   - If not → `IndexOutOfBoundsException`
2. `return elementData[2]`

That's it. Direct array access. O(1).

- This is WHY ArrayList is fast for reads.
- This is WHY it implements `RandomAccess`.

---

## ✦ DETAIL: HOW remove() WORKS

`list.remove(1)` (by index):

```text
┌────┬────┬────┬────┬────┐
│ a  │ b  │ c  │ d  │    │   remove(1) = remove "b"
└────┴────┴────┴────┴────┘
       ↓ shift left
┌────┬────┬────┬────┬────┐
│ a  │ c  │ d  │null│    │
└────┴────┴────┴────┴────┘

size was 4, now 3
Last slot set to null (let GC collect)
```

- `remove(index)` → O(n) — must shift
- `remove(object)` → O(n) — must search + shift

**`list.remove(Object o)`:**

1. Walk array, find first element where `o.equals(elementData[i])` is true.
2. Shift everything left.
3. Set last slot to null.

---

## ✦ DETAIL: HOW contains() / indexOf() WORK

`list.contains("c")`:

- Calls `indexOf("c")`
- Walks array from 0 to size-1
- For each element: `"c".equals(elementData[i])`
- Returns true if found
- O(n) — linear scan, no shortcut

For fast contains → use `HashSet` (O(1)).

---

## ✦ DETAIL: GROWTH SEQUENCE

**Capacity changes on add:**

```text
0 → 10 → 15 → 22 → 33 → 49 → 73 → 109 → ...
```

**Formula:**

```java
newCap = oldCap + (oldCap >> 1)
       = oldCap * 1.5 (integer math)
```

**WHY 1.5x?**

- → 2x wastes too much memory
- → 1.25x causes too many resizes
- → 1.5x is the sweet spot
- → Each resize copies ALL elements (expensive)

**★ PRE-SIZE when you know count:**

```java
new ArrayList<>(1_000_000)
```

- Avoids ~40 resizes for 1M elements
- HUGE performance difference in hot paths

---

## ✦ DETAIL: trimToSize() and ensureCapacity()

**`ensureCapacity(100)`:**

- Pre-allocate before bulk add
- Avoids multiple resizes
- Call BEFORE adding many elements

**`trimToSize()`:**

- Shrinks internal array to match size
- Frees wasted capacity
- Call AFTER you're done adding
- Saves memory for long-lived lists

**Example:**

```java
ArrayList<String> list = new ArrayList<>();
list.ensureCapacity(10_000);     // pre-allocate
for (...) list.add(item);        // no resizes!
list.trimToSize();               // free extra space
```

---

## ✦ DETAIL: modCount AND FAIL-FAST

ArrayList has an internal `int modCount` field.

- Incremented on every structural modification:
  - `add`
  - `remove`
  - `clear`
  - NOT `set`

**When you iterate with for-each or Iterator:**

- Iterator saves `expectedModCount = modCount`
- Each `next()` checks: `modCount == expectedModCount?`
- If not → `ConcurrentModificationException`

**★ Even in SINGLE thread:**

```java
for (String s : list) {
    list.remove(s);  // CME!
}
```

**SAFE ways to remove during iteration:**

1. `iterator.remove()`
2. `list.removeIf(s -> s.equals("x"))` (Java 8)
3. Use index loop BACKWARDS:

```java
for (int i = list.size()-1; i >= 0; i--) {
    if (...) list.remove(i);
}
```

---

## ✦ DETAIL: subList() — LIVE VIEW

```java
List<String> sub = list.subList(1, 4);
```

- NOT a copy! It's a VIEW into original
- Changes to sub change original
- Changes to original INVALIDATE sub

```java
sub.set(0, "X") → original[1] = "X"
list.add("new") → sub.get(0) = CME!
```

**For a real copy:**

```java
new ArrayList<>(list.subList(1, 4))
```

---

## ✦ DETAIL: SORTING

```java
list.sort(Comparator.naturalOrder())     // Java 8+
list.sort(Comparator.reverseOrder())
list.sort(Comparator.comparing(Person::getName))
list.sort(Comparator.comparing(Person::getAge)
          .thenComparing(Person::getName))

Collections.sort(list)                   // older way
```

**Under the hood:** TimSort (merge sort + insertion sort)

- O(n log n) time, O(n) space
- Stable (equal elements keep their order)

---

## ✦ DETAIL: CONVERSION

**Array → ArrayList:**

```java
new ArrayList<>(Arrays.asList(arr))
new ArrayList<>(List.of(arr))        // Java 9+
```

**ArrayList → Array:**

```java
String[] arr = list.toArray(new String[0])
String[] arr = list.toArray(String[]::new)  // Java 11+
```

**ArrayList → Stream:**

```java
list.stream().filter(...).collect(Collectors.toList())
```

**⚠ Arrays.asList(arr):**

- Returns fixed-size list backed by the array
- `set()` ✅  `add()` ❌  `remove()` ❌
- Changes reflect in original array!

---

## ✦ BIG-O SUMMARY

| Operation | Time | Why |
|---|---|---|
| `get(index)` | O(1) | array access |
| `set(index, e)` | O(1) | array access |
| `add(end)` | O(1)* | amortized |
| `add(index, e)` | O(n) | shift right |
| `remove(index)` | O(n) | shift left |
| `remove(object)` | O(n) | search + shift |
| `contains(o)` | O(n) | linear scan |
| `indexOf(o)` | O(n) | linear scan |
| `size()` | O(1) | field read |
| `isEmpty()` | O(1) | size == 0 |
| `clear()` | O(n) | null all slots |
| `sort()` | O(n logn) | TimSort |
| `iterator()` | O(1) | create iter |
| `toArray()` | O(n) | array copy |

\* amortized — occasional O(n) for resize

---

## ✦ THREAD SAFETY

ArrayList is NOT thread-safe.

**Options for concurrent access:**

### 1. Collections.synchronizedList

```java
Collections.synchronizedList(new ArrayList<>())
```

- Wraps every method in synchronized
- Must manually sync on iteration!

```java
synchronized(list) {
    for (String s : list) { ... }
}
```

### 2. CopyOnWriteArrayList

- Creates new array on every write
- Reads are lock-free, fast
- Writes are expensive (full copy)
- Best for: read-heavy, rarely modified lists
  - (e.g., listener lists, config)

### 3. Manual synchronization / Lock

---

## ✦ GOTCHAS

### ★ remove(int) vs remove(Object) on List<Integer>

```java
List<Integer> list = new ArrayList<>(List.of(1,2,3));

list.remove(1);                  // removes INDEX 1 → "2"
list.remove(Integer.valueOf(1)); // removes OBJECT 1
```

### ★ Capacity ≠ Size

```java
new ArrayList<>(100).size() → 0 (not 100!)
```

- capacity = internal array length
- size = actual element count

### ★ for-each + remove = CME

Use `removeIf()` or `iterator.remove()`.

### ★ asList trap

```java
int[] arr = {1, 2, 3};
List<int[]> wrong = Arrays.asList(arr);
// → List of ONE element (the array itself!)
// Because int[] is an Object, not int

Integer[] arr = {1, 2, 3};
List<Integer> right = Arrays.asList(arr); 
```

### ★ toArray() returns Object[]

```java
Object[] arr = list.toArray();              // Object[]
String[] arr = list.toArray(new String[0]); // String[]
// Always pass typed array to get the right type
```

### ★ null elements

```java
list.add(null);             // allowed
list.contains(null);        // works
list.sort(naturalOrder());  // NPE on compare!
```

### ★ Memory after clear()

```java
list.clear(); // sets all slots to null
// But internal array still takes memory!
// Call trimToSize() after clear to free it
```

---

## ✦ INTERVIEW QUESTIONS ON ARRAYLIST

### Q1: "How does ArrayList grow?"

- → 50% growth: `newCap = oldCap + oldCap >> 1`
- → `Arrays.copyOf` → `System.arraycopy` (native)
- → O(n) per resize, O(1) amortized add

### Q2: "ArrayList vs Array?"

- → Array: fixed size, can hold primitives, faster
- → ArrayList: resizable, only objects, more methods
- → ArrayList internally IS an array

### Q3: "How to make ArrayList thread-safe?"

- → synchronizedList, CopyOnWriteArrayList, or manual locking. Never use Vector.

### Q4: "Why is ArrayList faster than LinkedList for most use cases?"

- → Cache locality. ArrayList elements are contiguous in memory. CPU prefetcher loads nearby data.
- → LinkedList nodes are scattered across heap.
- → Even O(n) shift in ArrayList is fast because `System.arraycopy` is a native bulk memory move.

### Q5: "What is the initial capacity?"

- → Trick question. Java 8+: empty array, size 0.
- → First add grows to 10. NOT "default 10".

---

## ✦ SAY THIS

> "ArrayList is a resizable array backed by Object[].
>
> It grows by 50% when full — newCapacity equals oldCapacity plus oldCapacity right-shift 1 — using System.arraycopy which is a native bulk memory move.
>
> get is O(1) direct array access, add at end is O(1) amortized, but add or remove in the middle is O(n) because of shifting.
>
> It's not thread-safe — for concurrency I'd use CopyOnWriteArrayList for read-heavy cases or synchronizedList otherwise.
>
> I pre-size it when I know the count to avoid resizes."

