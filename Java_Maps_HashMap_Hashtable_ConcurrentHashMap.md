# HashMap vs Hashtable vs ConcurrentHashMap

One single note for **internal working** and **interview preparation**, in simple English.

**How to read this file**

1. Part 1 - Common ideas (hashing basics). Read this first. All three maps use these ideas.
2. Part 2 - HashMap (the most important one).
3. Part 3 - Hashtable (old, but asked in interviews).
4. Part 4 - ConcurrentHashMap (thread-safe, modern).
5. Part 5 - Comparison tables.
6. Part 6 - Interview questions with short answers.
7. Part 7 - Common mistakes and traps.
8. Part 8 - Last-minute revision sheet.

---

# PART 1 - COMMON IDEAS (HASHING BASICS)

## 1.1 What is a Map?

A Map stores data as **key-value pairs**.

| Key | Value |
|-----|-------|
| 101 | Arun  |
| 102 | Kumar |
| 103 | Ravi  |
| 104 | Arun  |

- Keys must be **unique**.
- Values can be **repeated**.
- If you `put()` the same key again, the **old value is replaced**.

```java
map.put(101, "Arun");
map.put(101, "Kumar");   // replaces "Arun"
// final: 101 = Kumar
```

## 1.2 How does hashing work? (Simple story)

Think of a **cupboard with numbered drawers**. Each drawer is a **bucket**.

When you store a key-value pair:

1. Java calls `key.hashCode()`. This gives an integer number.
2. Java converts this number into a **drawer number** (bucket index).
3. Java puts the entry in that drawer.

When you search for a key, Java repeats steps 1 and 2 and goes **straight to that drawer**. It does not search the whole map. This is why `get()` and `put()` are fast - **O(1) on average**.

## 1.3 Important words

| Word | Simple meaning |
|------|----------------|
| **Bucket** | One slot (drawer) in the internal array |
| **Capacity** | Total number of buckets in the array |
| **Size** | How many key-value pairs are stored right now |
| **Load factor** | How full the map can get before it grows. Default is 0.75 (75%) |
| **Threshold** | `capacity x load factor`. When size crosses this, the map resizes |
| **Collision** | Two different keys go to the same bucket |
| **Resize / Rehash** | Make a bigger array and move all entries into it |

**Capacity, size and load factor are three different things.** Interviewers like to test this.

## 1.4 hashCode() and equals()

- `hashCode()` helps to find the **bucket**.
- `equals()` helps to find the **correct key inside that bucket**.

Two rules:

1. If two objects are equal by `equals()`, they **must** have the same `hashCode()`.
2. Two objects can have the same `hashCode()` and still be **not equal**. (This is a collision.)

If you make your own class and use it as a key, **override both `equals()` and `hashCode()`**.

## 1.5 What is a collision? (Example)

Assume capacity = 11 and simple index = `hash % 11`.

```text
Key A: hash 15  ->  15 % 11 = 4
Key B: hash 26  ->  26 % 11 = 4
```

Both go to bucket 4. That is a collision.

Solution: keep **more than one entry in the same bucket** using a linked list (and in HashMap / ConcurrentHashMap, a Red-Black Tree if the list becomes long).

When Java searches in a bucket with many entries, it uses `hashCode()` to reach the bucket and then `equals()` to pick the right key.

## 1.6 Custom object as a key (example)

```java
class Temp {
    int value;

    Temp(int value) { this.value = value; }

    @Override
    public int hashCode() { return Integer.hashCode(value); }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Temp)) return false;
        Temp other = (Temp) obj;
        return this.value == other.value;
    }

    @Override
    public String toString() { return String.valueOf(value); }
}
```

```java
map.put(new Temp(15), "A");
map.put(new Temp(2),  "B");
map.put(new Temp(15), "C");   // same key as first, so value is replaced
// result: 15 = C, 2 = B
```

**Important:** Never change the fields used in `hashCode()` or `equals()` while the object is a key in the map. The entry may become impossible to find or remove.

## 1.7 Same three things apply everywhere

- Insertion order is **not guaranteed** in all three maps.
- None of them implements `RandomAccess` (that is only for some Lists).
- If you need insertion order: use `LinkedHashMap`. If you need sorted keys: use `TreeMap`.

---

# PART 2 - HASHMAP

## 2.1 What is HashMap?

- Package: `java.util`
- Implements `Map`, `Cloneable`, `Serializable`. Extends `AbstractMap`.
- Introduced in Java 1.2.
- **Not synchronized** (not thread-safe).
- Allows **one null key** and **many null values**.
- No insertion order guarantee.

**Interview definition (say this in the interview):**

> HashMap is a non-synchronized implementation of the Map interface. It stores data as key-value pairs using hashing. It allows one null key and multiple null values and does not guarantee insertion order.

## 2.2 Create a HashMap

```java
import java.util.HashMap;

HashMap<Integer, String> hm = new HashMap<>();
hm.put(101, "Arun");
hm.put(102, "Kumar");
hm.put(103, "Ravi");
System.out.println(hm);    // order not guaranteed
```

- `Integer` = key type, `String` = value type.
- `hm` = reference variable. `new HashMap<>()` = creates the object.

## 2.3 Null handling

```java
hm.put(null, "Arun");     // OK - one null key
hm.put(101, null);        // OK - null value
hm.put(102, null);        // OK - many null values are fine

hm.put(null, "Kumar");    // replaces the earlier null-key value
// null = Kumar
```

A null key always goes to **bucket 0** (its hash is treated as 0).

Because `get()` returns `null` both when the key is missing and when the value is null, use `containsKey()` if you need to know the difference.

## 2.4 Constructors

| Constructor | Meaning |
|-------------|---------|
| `new HashMap<>()` | Capacity 16, load factor 0.75. Array is created only when the first entry is added (lazy). |
| `new HashMap<>(20)` | You asked for 20. HashMap rounds it **up to a power of two** -> 32. |
| `new HashMap<>(20, 0.80f)` | Capacity 20 (rounded to 32), load factor 0.80 |
| `new HashMap<>(anotherMap)` | Copies all mappings from another map |

## 2.5 Capacity, threshold and resize (default)

```text
Initial capacity = 16
Load factor      = 0.75
Threshold        = 16 x 0.75 = 12
```

- After the 12th entry the map does **not** resize.
- When the **13th** entry is added (size becomes 13, which is more than 12), the map **resizes**.

Multiplication by hand: 75 x 16 = 1200. Since 0.75 has two decimal places, 1200 / 100 = **12**.

## 2.6 Internal working of HashMap

### Step A - Hash spreading

```java
hash = h ^ (h >>> 16);
```

- `h` = original `hashCode()`.
- `>>>` = unsigned right shift. `^` = XOR.
- Why? Bucket index uses only the **lower bits** of the hash. This line mixes the **upper 16 bits** into the lower 16 bits, so keys spread more evenly and fewer collisions happen.

### Step B - Bucket index

```java
index = (n - 1) & hash;     // n = capacity
```

Example: capacity 16, hash 21.

```text
index = (16 - 1) & 21
      = 15 & 21
      = 5
```

**Why `&` and not `%`?**
HashMap capacity is always a **power of two** (16, 32, 64...). For a power of two, `(n - 1) & hash` gives the same answer as `hash % n` (for non-negative hash), but a bit operation is faster than a division.

### Step C - Collision

Capacity 16, Key A hash = 21, Key B hash = 37.

```text
21 & 15 = 5
37 & 15 = 5
```

Both go to bucket 5 - a collision.

### Step D - How collisions are stored

1. Entries in the same bucket form a **linked list**.
2. In Java 8+, if one bucket's list reaches **8 entries** and the table capacity is **at least 64**, the list is converted into a **Red-Black Tree** (this is called *treeification*). Lookup in that bucket becomes O(log n) instead of O(n).
3. If the capacity is **less than 64**, HashMap **resizes instead** of making a tree.
4. When a tree becomes small again (about 6 entries, during resize), it turns back into a linked list.

New entries in a Java 8+ bucket are added at the **tail** of the list.

### Step E - put() step by step

```text
put(key, value)
      |
      v
 key.hashCode()
      |
      v
 spread hash:  h ^ (h >>> 16)
      |
      v
 index = (n - 1) & hash
      |
      v
 Is the bucket empty?
   |-- Yes --> create new node and place it
   |-- No  --> walk through the bucket:
                 same key found (hash same AND equals() true)?
                   |-- Yes --> replace the old value
                   |-- No  --> add new node at the end
                               (treeify if list is long enough)
      |
      v
 size++ ; if size > threshold --> resize()
```

### Step F - get() step by step

```text
get(key)
  -> hashCode -> spread -> index
  -> go to that bucket
  -> compare hash and equals() with entries one by one
  -> found: return the value
  -> not found: return null
```

### Step G - Resize (capacity x 2)

```text
Old capacity 16 -> New capacity 32 -> then 64 -> ...
```

What happens:

1. A new bigger array is created.
2. Every entry is moved into the new array.
3. Smart trick: because capacity doubles, each entry either **stays at the same index** or moves to **old index + old capacity**. HashMap checks just one bit: `hash & oldCapacity`.

Example (old capacity 16, new capacity 32):

```text
hash 21 = 10101 (binary)
   21 & 15 = 5     (old index)
   21 & 31 = 21    (new index = 5 + 16)   <- moved

hash 37 = 100101 (binary)
   37 & 15 = 5     (old index)
   37 & 31 = 5     (new index)            <- stayed
```

Resizing is costly. If you know roughly how many entries you will store, give a good initial capacity to avoid many resizes.

## 2.7 Is HashMap thread-safe?

**No.** If many threads modify a HashMap at the same time:

- Data can be **lost** (one thread's `put()` overwrites another's).
- Size can be wrong.
- In old Java 7, a concurrent resize could even create an **infinite loop** in a bucket.

Use `ConcurrentHashMap` (or `Collections.synchronizedMap`) for multi-threaded code.

## 2.8 Fail-fast iterator

HashMap keeps a counter called `modCount`. If the map is changed (put/remove) **while you are iterating** (and not through the iterator), the iterator throws `ConcurrentModificationException`. This is called **fail-fast**.

```java
for (Integer key : hm.keySet()) {
    hm.remove(key);     // ConcurrentModificationException
}
```

Safe way: use `Iterator.remove()` or `hm.entrySet().removeIf(...)`.

Fail-fast is a best-effort bug detector, not a thread-safety guarantee.

## 2.9 Important methods

| Method | What it does |
|--------|--------------|
| `put(k, v)` | Add or update. Returns old value (or null) |
| `get(k)` | Get value for key |
| `remove(k)` | Remove entry |
| `containsKey(k)` | Is key present? (fast, O(1)) |
| `containsValue(v)` | Is value present? (slow, O(n)) |
| `size()`, `isEmpty()`, `clear()` | Basic info / remove all |
| `keySet()`, `values()`, `entrySet()` | Views of keys, values, entries |
| `getOrDefault(k, d)` | Value, or default if missing |
| `putIfAbsent(k, v)` | Put only if key absent (or mapped to null) |
| `replace(k, v)` | Replace only if key exists |
| `computeIfAbsent(k, fn)` | Compute and store if absent |
| `merge(k, v, fn)` | Combine new value with existing value |

Counting words example (very common):

```java
Map<String, Integer> count = new HashMap<>();
for (String w : words) {
    count.merge(w, 1, Integer::sum);
}
```

## 2.10 Ways to iterate

```java
// 1. entrySet() - best when you need key AND value
for (Map.Entry<Integer, String> e : hm.entrySet()) {
    System.out.println(e.getKey() + " = " + e.getValue());
}

// 2. keySet() - only keys
for (Integer key : hm.keySet()) { System.out.println(key); }

// 3. values() - only values
for (String v : hm.values()) { System.out.println(v); }

// 4. forEach with lambda (Java 8)
hm.forEach((k, v) -> System.out.println(k + " = " + v));
```

## 2.11 Time complexity

| Operation | Average | Worst |
|-----------|---------|-------|
| `put()` | O(1) | O(n) (O(log n) with tree bins) |
| `get()` | O(1) | O(n) (O(log n) with tree bins) |
| `remove()` | O(1) | O(n) |
| `containsKey()` | O(1) | O(n) |
| `containsValue()` | O(n) | O(n) |

---

# PART 3 - HASHTABLE

## 3.1 What is Hashtable?

- Package: `java.util`
- Implements `Map`, `Cloneable`, `Serializable`. Extends the old `Dictionary` class.
- Introduced in **Java 1.0** (a **legacy** class).
- Its methods are **synchronized**.
- **No null key and no null value** (throws `NullPointerException`).
- No insertion order guarantee.

**Interview definition:**

> Hashtable is a legacy, synchronized implementation of the Map interface. It stores key-value pairs using hashing. It does not allow null keys or null values.

## 3.2 Create and null behaviour

```java
Hashtable<Integer, String> ht = new Hashtable<>();
ht.put(101, "Arun");
ht.put(null, "Arun");   // NullPointerException
ht.put(102, null);      // NullPointerException
```

Why no nulls? Hashtable calls `key.hashCode()` and `value` methods directly, so null causes `NullPointerException`. It is also an old design decision that avoids the "is it missing or is it null?" confusion.

## 3.3 Constructors

| Constructor | Meaning |
|-------------|---------|
| `new Hashtable<>()` | Capacity **11**, load factor 0.75 |
| `new Hashtable<>(20)` | Capacity 20 (used as it is - **not** rounded to power of two) |
| `new Hashtable<>(20, 0.80f)` | Capacity 20, load factor 0.80 |
| `new Hashtable<>(anotherMap)` | Copy of another map |

Unlike HashMap, the array is created **immediately** (not lazily).

## 3.4 Capacity, threshold and resize (default)

```text
Initial capacity = 11
Load factor      = 0.75
Threshold        = 11 x 0.75 = 8.25  ->  8 (integer)
```

- With 8 entries stored, adding the **9th** entry triggers a resize.
- New capacity formula:

```text
New capacity = Old capacity x 2 + 1
11 x 2 + 1 = 23
```

(HashMap doubles; Hashtable doubles and adds 1.)

## 3.5 Internal working of Hashtable

### Bucket index

```java
index = (hash & 0x7FFFFFFF) % table.length;
```

- `hash & 0x7FFFFFFF` makes the hash **non-negative**.
- `% table.length` gives the bucket.
- **No hash spreading** (`h ^ (h >>> 16)` is not used).
- Capacity is **not** a power of two, so `%` is used, not `&`.

Simple example: capacity 11, hash 15 -> 15 % 11 = 4. Hash 23 -> 23 % 11 = 1.

### Collision

Entries in the same bucket are linked in a **linked list only**. There is **no Red-Black Tree** in Hashtable. A new entry is added at the **head** of the bucket's list.

### Thread safety

Every important method (`put`, `get`, `remove`, `size`...) is marked `synchronized`. That means the **whole table has one lock** (the Hashtable object itself).

- Only **one thread at a time** can use the map, even if the threads touch different buckets.
- This makes Hashtable **slow** when many threads are used.

**Trap:** Individual methods are safe, but a **sequence** of calls is not automatically atomic:

```java
if (!ht.containsKey(k)) {   // thread 1 checks
    ht.put(k, v);           // thread 2 may put in between!
}
```

Use `putIfAbsent()` or lock externally.

## 3.6 Methods

Similar to HashMap: `put`, `get`, `remove`, `containsKey`, `containsValue`, `size`, `isEmpty`, `clear`, `putAll`, `putIfAbsent`, `replace`, `keySet`, `values`, `entrySet`.

Extra **legacy** methods:

- `keys()` - returns an `Enumeration` of keys
- `elements()` - returns an `Enumeration` of values
- `contains(value)` - same as `containsValue()`

```java
Enumeration<Integer> e = ht.keys();
while (e.hasMoreElements()) {
    System.out.println(e.nextElement());
}
```

## 3.7 Iterators

- `Enumeration` (from `keys()` / `elements()`) is **not fail-fast**.
- Iterators from `keySet()`, `values()`, `entrySet()` **are fail-fast**.

## 3.8 Time complexity

Same as HashMap (average O(1) for put/get/remove/containsKey, O(n) for containsValue). Because of the single lock, real speed under many threads is worse.

## 3.9 Should you use it?

Mostly **no** for new code. It is found in old/legacy applications. Use `HashMap` for single-thread code and `ConcurrentHashMap` for multi-thread code.

---

# PART 4 - CONCURRENTHASHMAP

## 4.1 What is ConcurrentHashMap?

- Package: `java.util.concurrent`
- Implements `ConcurrentMap` (which extends `Map`) and `Serializable`. Extends `AbstractMap`.
- Introduced in **Java 1.5**.
- **Thread-safe**, built for many threads reading and writing at the same time.
- **No null key and no null value.**
- No insertion order guarantee.

**Interview definition:**

> ConcurrentHashMap is a thread-safe implementation of the ConcurrentMap interface. It supports concurrent access by many threads and provides atomic operations like putIfAbsent, compute and merge, without locking the entire map for every operation.

## 4.2 Create it

```java
import java.util.concurrent.ConcurrentHashMap;

ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<>();
map.put(101, "Arun");
map.put(102, "Kumar");
```

## 4.3 Why null keys and values are not allowed

In a multi-thread world, `get(key)` returning `null` is confusing if null values were allowed. It could mean:

1. The key is **not present**, or
2. The key is present and its value is **null**.

In a normal map you can call `containsKey()` to check. But in a concurrent map, **another thread can change the map between your two calls**, so the answer may be wrong. To avoid this problem, ConcurrentHashMap simply **does not allow null**. So `null` from `get()` always means "no mapping".

## 4.4 Constructors

| Constructor | Meaning |
|-------------|---------|
| `new ConcurrentHashMap<>()` | Capacity 16, load factor 0.75, table created lazily |
| `new ConcurrentHashMap<>(20)` | Requested 20; implementation picks a suitable power-of-two size |
| `new ConcurrentHashMap<>(20, 0.80f)` | Capacity and load factor |
| `new ConcurrentHashMap<>(20, 0.75f, 4)` | Capacity, load factor, **concurrency level** |
| `new ConcurrentHashMap<>(anotherMap)` | Copy of another map |

**Concurrency level note:** In Java 8+, concurrencyLevel is only a **sizing hint**. It does not create a fixed number of segments or locks.

## 4.5 Capacity and threshold

```text
Initial capacity = 16
Load factor      = 0.75
Threshold        = 16 x 0.75 = 12
```

Capacity is a power of two and **doubles** on resize (16 -> 32 -> 64).
The exact threshold handling inside the code is slightly different from HashMap (especially during initialization and concurrent resizing), but for interviews "16, 0.75, 12, doubles" is enough.

## 4.6 Internal working of ConcurrentHashMap

### Hash spreading and index

```java
hash  = (h ^ (h >>> 16)) & 0x7fffffff;   // spread, and remove sign bit
index = (n - 1) & hash;
```

Same idea as HashMap, but the sign bit is also cleared (the code uses negative hash values for special internal nodes).

### Collision handling

Linked list -> Red-Black Tree (Java 8+) when the bucket has 8+ entries and table size is at least 64. Otherwise the table resizes.

### How is it thread-safe? (Most important interview topic)

**Old design - Java 7:**
The map was divided into **segments** (default 16). Each segment had its own `ReentrantLock`. At most 16 threads could write at the same time.

**New design - Java 8 and later (no segments):**

1. **CAS (Compare-And-Swap)** for an empty bucket.
2. **`synchronized` on the first node of a bucket** when the bucket already has entries.
3. **`volatile`** fields so that all threads see the latest table and node values.
4. **Reads (`get()`) normally take no lock.**

**What is CAS?**
CAS is a CPU-level atomic operation. A thread says: *"Set this slot to the new value only if it still holds the old value I expect."* If another thread changed it first, CAS fails and the thread retries. No lock is needed.

### put() step by step (simple)

```text
put(key, value)
      |
      v
 null key or null value?  -> NullPointerException
      |
      v
 hash = spread(key.hashCode())
      |
      v
 Table not created yet?  -> create it (only one thread wins using CAS)
      |
      v
 index = (n - 1) & hash
      |
      v
 Is the bucket empty?
   |-- Yes --> CAS: put the new node there
   |            (if CAS fails, another thread got in first; try again)
   |-- No  --> Is a resize going on for this bucket?
   |             |-- Yes --> help to resize, then retry
   |             |-- No  --> synchronized (first node of bucket)
   |                           walk list / tree:
   |                             key found (equals) -> update value
   |                             key not found      -> add new node
   |                           treeify if the list is long
      |
      v
 update the size counter; check if resize is needed
```

Only **that one bucket** is locked. Threads working on other buckets are not blocked.

### get() step by step

```text
get(key) -> hash -> index -> read bucket (no lock) -> compare with equals() -> return value or null
```

### Cooperative resizing

When resizing, many threads can **help** to move buckets to the new table. A moved bucket is marked with a special "forwarding" node so other threads know to look in the new table. One thread does not do all the work alone.

### size() is approximate under concurrency

ConcurrentHashMap does not keep one single counter (it would become a bottleneck). It uses a base counter plus extra counter cells. So `size()` during heavy concurrent updates is a **snapshot-like estimate**. For a large map, `mappingCount()` returns a `long`.

## 4.7 Atomic methods (very important)

Each call below is **atomic** for the key.

| Method | What it does |
|--------|--------------|
| `putIfAbsent(k, v)` | Put only if key is absent |
| `remove(k, v)` | Remove only if key maps to v |
| `replace(k, v)` | Replace only if key exists |
| `replace(k, old, new)` | Replace only if current value equals old |
| `computeIfAbsent(k, fn)` | Compute and insert if absent |
| `computeIfPresent(k, fn)` | Compute new value if present |
| `compute(k, fn)` | Compute new mapping for key |
| `merge(k, v, fn)` | Combine value with existing |

```java
ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<>();
map.put(101, "Arun");
map.putIfAbsent(101, "Kumar");   // ignored, key exists
map.putIfAbsent(102, "Ravi");    // added
// {101=Arun, 102=Ravi}
```

Thread-safe counter:

```java
ConcurrentHashMap<String, Integer> count = new ConcurrentHashMap<>();
count.merge("apple", 1, Integer::sum);   // safe from many threads
```

**Rules for compute / merge functions:** keep them **short and quick**, and **do not update other entries of the same map** inside the function (it can cause a deadlock or an error).

## 4.8 Iterators are weakly consistent

- They **never throw** `ConcurrentModificationException`.
- They may or may not show changes made after the iterator was created.
- They are **not a frozen snapshot** of the map.

## 4.9 Extra: bulk operations

Java 8 added parallel-style methods such as `forEach(parallelismThreshold, ...)`, `reduce(...)`, `search(...)`. Good to know the names only.

## 4.10 Time complexity

| Operation | Average | Note |
|-----------|---------|------|
| `put()` | O(1) | May wait for other threads on the same bucket |
| `get()` | O(1) | Usually no lock |
| `remove()` | O(1) | Bucket-level coordination |
| `containsKey()` | O(1) | Uses hashing |
| `containsValue()` | O(n) | Scans the table |
| `size()` | about O(1) | May be a transient value under concurrent updates |

## 4.11 ConcurrentHashMap vs Collections.synchronizedMap

```java
Map<Integer, String> m = Collections.synchronizedMap(new HashMap<>());
```

| Feature | synchronizedMap | ConcurrentHashMap |
|---------|-----------------|-------------------|
| Thread-safe | Yes | Yes |
| Lock | **One lock** for the whole map | Fine-grained (CAS + per-bucket) |
| Null key / value | Depends on wrapped map (HashMap allows) | Not allowed |
| Iteration | You **must** synchronize manually | Weakly consistent, no need |
| Speed with many threads | More waiting | Usually better |

Iterating a synchronized map:

```java
synchronized (m) {
    for (Map.Entry<Integer, String> e : m.entrySet()) {
        System.out.println(e.getKey() + " = " + e.getValue());
    }
}
```

---

# PART 5 - COMPARISON TABLES

## 5.1 HashMap vs Hashtable vs ConcurrentHashMap (MOST IMPORTANT)

| Feature | HashMap | Hashtable | ConcurrentHashMap |
|---------|---------|-----------|-------------------|
| Package | `java.util` | `java.util` | `java.util.concurrent` |
| Introduced | Java 1.2 | Java 1.0 | Java 1.5 |
| Parent class | AbstractMap | Dictionary | AbstractMap |
| Thread-safe | **No** | Yes (all methods synchronized) | Yes (CAS + bucket-level lock) |
| Locking | None | **One lock for whole table** | Only the **bucket** being changed |
| Null key | 1 allowed | Not allowed | Not allowed |
| Null values | Allowed | Not allowed | Not allowed |
| Default capacity | 16 | 11 | 16 |
| Default load factor | 0.75 | 0.75 | 0.75 |
| Capacity is power of 2? | Yes | No | Yes |
| Bucket index | `(n-1) & hash` | `(hash & 0x7FFFFFFF) % n` | `(n-1) & hash` |
| Hash spreading | Yes (`h ^ h>>>16`) | No | Yes (and sign bit removed) |
| Resize formula | old x 2 | old x 2 + 1 | old x 2 (many threads can help) |
| Collision structure | List + Red-Black Tree (Java 8+) | Linked list only | List + Red-Black Tree (Java 8+) |
| Iterator | Fail-fast | Fail-fast (Enumeration is not) | Weakly consistent |
| Speed (single thread) | Fastest | Slower (lock cost) | Slightly slower than HashMap |
| Speed (many threads) | Unsafe | Slow (one lock) | Best |
| Today's use | Everyday single-thread use | Legacy only | Concurrent use |

## 5.2 HashMap vs LinkedHashMap vs TreeMap

| Feature | HashMap | LinkedHashMap | TreeMap |
|---------|---------|---------------|---------|
| Order | No guarantee | Insertion order | Sorted by key |
| Null key | One allowed | One allowed | Not allowed (natural ordering) |
| Null values | Allowed | Allowed | Allowed |
| get / put | O(1) average | O(1) average | O(log n) |
| Internal structure | Hash table | Hash table + linked list | Red-Black Tree |
| Use when | General storage | Need insertion order | Need sorted keys |

## 5.3 Which one to use?

| Situation | Use |
|-----------|-----|
| Single thread, normal use | `HashMap` |
| Multiple threads reading and updating | `ConcurrentHashMap` |
| Maintaining old code | `Hashtable` (leave it, or migrate) |
| Need insertion order | `LinkedHashMap` |
| Need sorted keys | `TreeMap` |
| Need null key or null value in a thread-safe map | `Collections.synchronizedMap(new HashMap<>())` |

---

# PART 6 - INTERVIEW QUESTIONS WITH SHORT ANSWERS

### Basic

**1. What is HashMap?**
A non-synchronized `Map` implementation that stores key-value pairs using hashing. It allows one null key and many null values and does not keep insertion order.

**2. Can we store duplicate keys?**
No. If you `put()` the same key again, the old value is replaced. Duplicate values are allowed.

**3. What are the default capacity and load factor of HashMap?**
Capacity 16 and load factor 0.75. Threshold = 12.

**4. What is the difference between capacity and size?**
Capacity = number of buckets. Size = number of entries stored.

**5. What is load factor?**
It decides how full the map can become before it resizes. With 0.75, the map resizes when it is 75% full.

**6. How many null keys can a HashMap have?**
Only one. A second `put(null, ...)` replaces the value of the first.

### Internal working

**7. How does HashMap work internally?**
It has an array of buckets. For `put()`, it calls `hashCode()`, spreads the hash, finds the index using `(n-1) & hash`, and stores the entry in that bucket. If the bucket already has entries, it checks keys using `equals()`. Same key means replace the value; a new key is added to the list/tree. When size crosses the threshold, the table doubles.

**8. What is a hash collision? How does HashMap handle it?**
When two different keys go to the same bucket. HashMap keeps them in a linked list, and in Java 8+ converts the list to a Red-Black Tree when it has 8 or more entries and the capacity is at least 64.

**9. Why does HashMap use `(n-1) & hash` instead of `hash % n`?**
Capacity is a power of two, so both give the same result, but the bit operation is faster.

**10. Why is hash spreading `h ^ (h >>> 16)` used?**
The bucket index uses only the lower bits. Spreading mixes the higher bits into the lower bits, so there are fewer collisions.

**11. Why is HashMap capacity always a power of two?**
It makes the index calculation `(n-1) & hash` possible, and makes resizing simple (each entry stays or moves by exactly the old capacity).

**12. When does HashMap convert a list to a tree? When back?**
When a bucket reaches 8 entries and capacity is at least 64. It goes back to a list when it shrinks to about 6 entries.

**13. How does resizing work?**
A new array of double size is created, and the entries are moved to new positions. Each entry stays at the same index or moves to `oldIndex + oldCapacity`.

**14. What is the role of `hashCode()` and `equals()`?**
`hashCode()` finds the bucket. `equals()` finds the exact key within the bucket.

**15. Can two different objects have the same hashCode?**
Yes. That is a collision. They are then separated using `equals()`.

**16. What if two equal objects have different hashCodes?**
It breaks the contract. They may go to different buckets, so the map may store "duplicate" keys and `get()` may fail.

**17. What if we use a custom class as a key without overriding `hashCode()` and `equals()`?**
The default `Object` versions compare by memory address. Two objects with the same data are treated as different keys, so `get()` with a new but equal object returns null.

**18. Can we use a mutable object as a key?**
It is risky. If the fields used in `hashCode()` change after insertion, the entry is placed in the old bucket but searched in the new one, so it cannot be found. Use immutable keys like `String` and `Integer`.

**19. What is the time complexity of `get()` and `put()`?**
O(1) on average. Worst case O(n), or O(log n) with tree bins.

**20. Why is String a good key?**
It is immutable, caches its hash code, and has well-implemented `equals()` and `hashCode()`.

### Thread safety

**21. Is HashMap thread-safe?**
No. Concurrent writes can lose data or give wrong results.

**22. What is fail-fast?**
If a HashMap is structurally modified during iteration (other than through the iterator), the iterator throws `ConcurrentModificationException`.

**23. Why is Hashtable slow?**
All methods are synchronized on one lock, so only one thread can use the table at a time.

**24. How does ConcurrentHashMap achieve thread safety?**
In Java 8+: CAS for empty buckets, `synchronized` on the first node of a non-empty bucket, `volatile` for visibility, and lock-free reads. Java 7 used segment locks; that design is removed.

**25. What is CAS?**
Compare-And-Swap: an atomic CPU operation that updates a value only if it still has the expected old value. If not, the thread retries.

**26. Why does ConcurrentHashMap not allow null key or value?**
In a concurrent map, `get()` returning null would be ambiguous (missing key or null value), and `containsKey()` + `get()` is not atomic. Prohibiting null removes the confusion.

**27. What are weakly consistent iterators?**
Iterators that never throw `ConcurrentModificationException`, may show some changes made after they were created, and are not a fixed snapshot.

**28. Is `if (!map.containsKey(k)) map.put(k, v);` safe in ConcurrentHashMap?**
No. Two operations are not atomic together. Use `putIfAbsent()`, `computeIfAbsent()` or `merge()`.

**29. How is ConcurrentHashMap different from `Collections.synchronizedMap()`?**
synchronizedMap uses one lock for the whole map and needs manual locking during iteration. ConcurrentHashMap uses fine-grained locking and CAS, so many threads can work at the same time.

**30. What is the concurrency level in ConcurrentHashMap?**
In Java 7 it was the number of segments. In Java 8+ it is only a sizing hint for the initial table.

**31. What is cooperative resizing?**
Several threads help to move buckets to the new table during a resize, so one thread does not do all the work.

**32. Is `size()` exact in ConcurrentHashMap?**
Only when no updates are in progress. Under concurrent updates it may be a transient value. Use `mappingCount()` for large maps.

### Comparison

**33. HashMap vs Hashtable?**
HashMap: not synchronized, allows one null key and null values, faster, Java 1.2, capacity 16, resize x2. Hashtable: synchronized, no nulls, legacy, Java 1.0, capacity 11, resize x2+1.

**34. Hashtable vs ConcurrentHashMap?**
Hashtable locks the whole table for every operation. ConcurrentHashMap locks only the bucket it changes and reads without lock, so it scales much better.

**35. Why prefer ConcurrentHashMap over Hashtable?**
Better performance with many threads, atomic helper methods (`putIfAbsent`, `compute`, `merge`), and non-fail-fast iterators.

**36. How to get a sorted or insertion-ordered map?**
`TreeMap` for sorted, `LinkedHashMap` for insertion order.

**37. How do you make a HashMap thread-safe?**
Use `ConcurrentHashMap`, or `Collections.synchronizedMap(new HashMap<>())`, or external locking.

---

# PART 7 - COMMON MISTAKES AND TRAPS

1. **Using HashMap in multiple threads** without any protection.
2. **Check-then-act** with ConcurrentHashMap (`containsKey` then `put`). Use atomic methods.
3. **Using a mutable object as key** and then changing it.
4. **Overriding only `equals()` or only `hashCode()`**. Always override both.
5. **Expecting insertion order** from HashMap/Hashtable/ConcurrentHashMap.
6. **Putting null** in Hashtable or ConcurrentHashMap (NullPointerException).
7. **Modifying a HashMap while looping** over it (ConcurrentModificationException). Use `Iterator.remove()` or `removeIf()`.
8. **Updating other keys inside `computeIfAbsent`/`compute`/`merge`** on the same ConcurrentHashMap.
9. **Thinking `get()` null always means "missing"** in HashMap. It can be a null value. Use `containsKey()`.
10. **Thinking `concurrencyLevel` creates segments** in Java 8+. It does not.
11. **Thinking Hashtable is "fully safe"**. Single methods are safe, but multi-step logic is not.
12. **Not setting initial capacity** when the size is known. This causes many costly resizes. A rough formula: `expectedSize / 0.75 + 1`.

---

# PART 8 - LAST-MINUTE REVISION SHEET

## 8.1 Quick facts table

| Point | HashMap | Hashtable | ConcurrentHashMap |
|-------|---------|-----------|-------------------|
| Package | java.util | java.util | java.util.concurrent |
| Since | 1.2 | 1.0 | 1.5 |
| Thread-safe | No | Yes (whole-table lock) | Yes (bucket-level) |
| Null key | 1 | No | No |
| Null value | Yes | No | No |
| Default capacity | 16 | 11 | 16 |
| Load factor | 0.75 | 0.75 | 0.75 |
| Threshold (default) | 12 | 8 | 12 |
| Resize | x2 | x2 + 1 | x2 (cooperative) |
| Index formula | (n-1) & hash | (hash & 0x7FFFFFFF) % n | (n-1) & hash |
| Collision | List + Tree | List | List + Tree |
| Iterator | Fail-fast | Fail-fast | Weakly consistent |
| Use | Normal | Legacy | Concurrent |

## 8.2 Numbers to remember

- HashMap: **16**, **0.75**, threshold **12**, resize on **13th** entry, tree at **8** entries (and capacity **64**), untree at **6**.
- Hashtable: **11**, **0.75**, threshold **8**, resize on **9th** entry, new capacity **2n + 1** (11 -> 23).
- ConcurrentHashMap: **16**, **0.75**, threshold **12**, doubles.

## 8.3 One-line memory tricks

- **HashMap** = fast, **not safe**, null allowed.
- **Hashtable** = **old**, one lock, no null.
- **ConcurrentHashMap** = **safe and fast**, bucket lock + CAS, no null.
- `hashCode()` -> **which bucket**. `equals()` -> **which key**.
- HashMap uses `&` because capacity is a **power of two**. Hashtable uses `%` because capacity is **11, 23...** (not power of two).

## 8.4 Flow to say in an interview (HashMap `put`)

```text
key -> hashCode() -> spread hash -> bucket index
    -> empty bucket?  yes: add node
                      no : compare keys with equals()
                           same key: replace value
                           new key : add to list/tree
    -> size > threshold?  yes: resize (double the capacity)
```

## 8.5 30-second answer: "Difference between HashMap, Hashtable and ConcurrentHashMap"

> HashMap is not thread-safe, but it is the fastest. It allows one null key and many null values. Hashtable is an old thread-safe class where every method is synchronized, so only one thread can use it at a time, and it allows no nulls. ConcurrentHashMap is the modern thread-safe map. In Java 8 and later it uses CAS and locks only the bucket being changed, so many threads can work at the same time. It also does not allow null keys or values. For new code, I use HashMap in single-thread cases and ConcurrentHashMap in multi-thread cases.

## 8.6 30-second answer: "How does ConcurrentHashMap work internally?"

> It has an array of buckets like HashMap. For an empty bucket, a thread places the node using CAS without any lock. If the bucket already has entries, the thread locks only the first node of that bucket using `synchronized` and then updates the list or tree. Reads are normally lock-free because the fields are volatile. When the table needs to grow, many threads can help to move the buckets. Because of this, threads working on different buckets do not block each other.

---

**Study tip:** First master Part 1 (hashCode, equals, bucket, collision, load factor). After that, HashMap is easy, and Hashtable and ConcurrentHashMap become "HashMap + what is different".

Happy learning!
