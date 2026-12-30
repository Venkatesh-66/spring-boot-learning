# HashMap vs Hashtable vs ConcurrentHashMap (Short Interview Notes)

## 1. Basics (same for all three)

- A Map stores **key-value pairs**. Keys are unique. Values can repeat.
- Same key again with `put()` -> **old value is replaced**.
- No insertion order guarantee.
- Inside, there is an **array of buckets**.
- `hashCode()` finds the **bucket**. `equals()` finds the **exact key** in that bucket.
- **Collision** = two different keys go to the same bucket.
- **Capacity** = number of buckets. **Size** = number of entries.
- **Load factor 0.75** -> map resizes when it is 75% full. Threshold = capacity x 0.75.

## 2. How put() works (simple)

```text
key -> hashCode() -> bucket index
    -> bucket empty?  add entry
    -> bucket not empty?  check keys with equals()
          same key: replace value
          new key : add to the bucket
    -> size > threshold?  resize (make bigger array)
```

## 3. The three maps

| | HashMap | Hashtable | ConcurrentHashMap |
|---|---|---|---|
| Thread-safe | No | Yes (one lock on whole table) | Yes (locks only one bucket + CAS) |
| Null key | 1 allowed | Not allowed | Not allowed |
| Null value | Allowed | Not allowed | Not allowed |
| Default capacity | 16 | 11 | 16 |
| Load factor | 0.75 | 0.75 | 0.75 |
| Threshold | 12 | 8 | 12 |
| Resize | old x 2 | old x 2 + 1 | old x 2 |
| Index formula | `(n-1) & hash` | `(hash & 0x7FFFFFFF) % n` | `(n-1) & hash` |
| Collision | List + Red-Black Tree | List only | List + Red-Black Tree |
| Iterator | Fail-fast | Fail-fast | Weakly consistent |
| Since | Java 1.2 | Java 1.0 | Java 1.5 |
| Use | Normal, single thread | Old/legacy code | Multi-thread code |

## 4. Key points to remember

**HashMap**
- Not thread-safe. Fastest.
- Capacity is always a **power of 2**, so it uses `&` instead of `%` (faster).
- Hash spreading `h ^ (h >>> 16)` reduces collisions.
- List becomes a **Red-Black Tree** when a bucket has **8+ entries** and capacity is **64+**.
- Fail-fast: changing the map while looping throws `ConcurrentModificationException`.

**Hashtable**
- Old class. Every method is `synchronized` -> only one thread at a time -> slow.
- Single methods are safe, but `containsKey()` + `put()` together is **not** atomic.

**ConcurrentHashMap**
- Empty bucket -> **CAS** (no lock). Non-empty bucket -> `synchronized` on that bucket only.
- `get()` normally takes no lock.
- Java 7 used segments. **Java 8+ does not.**
- No null because `get()` returning null would be confusing in multi-thread code (missing key or null value?).
- Use atomic methods: `putIfAbsent()`, `compute()`, `merge()`.
- Iterator never throws `ConcurrentModificationException`.

## 5. Quick interview Q&A

**1. HashMap vs Hashtable?**
HashMap is not synchronized, allows one null key and null values, and is faster. Hashtable is synchronized, allows no nulls, and is a legacy class.

**2. Hashtable vs ConcurrentHashMap?**
Hashtable locks the whole table. ConcurrentHashMap locks only the bucket being changed, so many threads can work together.

**3. How does HashMap work internally?**
`hashCode()` -> bucket index -> check with `equals()` -> replace or add -> resize if size crosses threshold.

**4. What is a collision and how is it handled?**
Two keys in the same bucket. Handled with a linked list, and a Red-Black Tree in Java 8+ when the list gets long.

**5. Why is capacity a power of 2 in HashMap?**
So `(n-1) & hash` can be used. It is faster than `%`.

**6. Default capacity and load factor?**
HashMap: 16 and 0.75. Hashtable: 11 and 0.75. ConcurrentHashMap: 16 and 0.75.

**7. What if we use a custom key without `equals()` and `hashCode()`?**
Two objects with the same data are treated as different keys, so `get()` fails.

**8. Why use immutable keys like String?**
If a key's fields change after insertion, its hash changes and the entry cannot be found.

**9. How does ConcurrentHashMap stay thread-safe?**
CAS for empty buckets, `synchronized` on one bucket for non-empty buckets, and `volatile` for visibility.

**10. What is CAS?**
An atomic operation: update a value only if it still has the expected old value. If not, retry. No lock needed.

**11. Why no null in ConcurrentHashMap?**
`get()` returning null would not tell you if the key is missing or the value is null. Another thread can change the map between `containsKey()` and `get()`.

**12. Is `if (!map.containsKey(k)) map.put(k, v)` safe?**
No. Use `putIfAbsent()`.

**13. What is fail-fast vs weakly consistent?**
Fail-fast (HashMap) throws `ConcurrentModificationException` if the map changes during looping. Weakly consistent (ConcurrentHashMap) never throws and may or may not show new changes.

**14. ConcurrentHashMap vs `Collections.synchronizedMap()`?**
synchronizedMap uses one lock for the whole map. ConcurrentHashMap uses finer locking, so it is faster with many threads.

## 6. 30-second answer

> HashMap is fast but not thread-safe, and allows one null key. Hashtable is an old thread-safe class with one lock for the whole table, so it is slow, and it allows no nulls. ConcurrentHashMap is the modern thread-safe map. It uses CAS and locks only one bucket, so many threads can work at the same time. It also allows no nulls. I use HashMap for single-thread code and ConcurrentHashMap for multi-thread code.
