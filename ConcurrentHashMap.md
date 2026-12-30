# ConcurrentHashMap in Java

Simple notes for Java Collections and interview preparation.

## 1. What is ConcurrentHashMap?

`ConcurrentHashMap` is a Java class that stores data as **key-value
pairs** and is designed for use by multiple threads.

-   Package: `java.util.concurrent`
-   It implements the `ConcurrentMap` interface, which extends the `Map`
    interface.
-   It is thread-safe.
-   It allows multiple threads to read and update the map concurrently.
-   It does not allow null keys or null values.
-   It does not guarantee insertion order.
-   It uses hashing to store and find entries.

Example:

  Key   Value
  ----- -------
  101   Arun
  102   Kumar
  103   Ravi
  104   Arun

Keys must be unique, but values can be repeated.

**Interview definition:**

ConcurrentHashMap is a thread-safe implementation of the `ConcurrentMap`
interface. It supports concurrent access by multiple threads and
provides atomic operations for common key-value updates without locking
the entire map for every operation.

## 2. Create a ConcurrentHashMap

``` java
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentHashMapDemo {
    public static void main(String[] args) {

        ConcurrentHashMap<Integer, String> map =
                new ConcurrentHashMap<>();

        map.put(101, "Arun");
        map.put(102, "Kumar");
        map.put(103, "Ravi");

        System.out.println(map);
    }
}
```

In this declaration:

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();
```

-   `Integer` is the key type.
-   `String` is the value type.
-   `map` is the reference variable.
-   `new ConcurrentHashMap<>()` creates the object.

The output order is not guaranteed.

## 3. Main characteristics

### 3.1 Insertion order is not preserved

ConcurrentHashMap does not guarantee that entries will be returned in
the order in which they were inserted.

It uses hashing to place entries into buckets.

If you need insertion order, `ConcurrentHashMap` is not the appropriate
collection. Also remember that `LinkedHashMap` is not thread-safe by
default.

### 3.2 Duplicate keys are not allowed

``` java
map.put(101, "Arun");
map.put(101, "Kumar");
```

The second `put()` replaces the old value.

The final mapping is:

``` text
101 = Kumar
```

-   Duplicate keys: not stored as separate entries.
-   Duplicate values: allowed.

### 3.3 Different object types can be used

A ConcurrentHashMap can hold different types if its generic types are
declared as `Object`.

``` java
ConcurrentHashMap<Object, Object> map =
        new ConcurrentHashMap<>();

map.put(101, "Arun");
map.put("Age", 25);
map.put(10.5, true);
```

But this will not compile with `ConcurrentHashMap<Integer, String>`
because that declaration only allows Integer keys and String values.

### 3.4 Null keys and values are not allowed

Unlike HashMap, ConcurrentHashMap does not allow null keys or null
values.

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(null, "Arun"); // NullPointerException
map.put(101, null);    // NullPointerException
```

Why are null values not allowed?

One important reason is that concurrent operations such as `get()`
return `null` when a key has no mapping. If null values were allowed, it
would be difficult to distinguish between:

-   The key is not present.
-   The key is present and its value is null.

ConcurrentHashMap avoids this ambiguity by prohibiting null keys and
values.

### 3.5 ConcurrentHashMap is thread-safe

ConcurrentHashMap is designed for multiple threads to access and modify
the same map safely.

Example:

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

Thread t1 = new Thread(() -> {
    map.put(101, "Arun");
});

Thread t2 = new Thread(() -> {
    map.put(102, "Kumar");
});

t1.start();
t2.start();
```

Both threads can update the map concurrently.

Unlike a synchronized Hashtable, ConcurrentHashMap does not use one
single lock for the entire map for every update. It uses techniques such
as CAS (Compare-And-Swap) and synchronization at the bucket/bin level in
modern Java implementations.

**Important:** Thread-safe individual operations do not automatically
make a sequence of multiple operations atomic. Use atomic map methods
such as `putIfAbsent()`, `compute()` or `merge()` when appropriate.

### 3.6 Interfaces and parent class

ConcurrentHashMap:

-   Implements `ConcurrentMap`.
-   `ConcurrentMap` extends `Map`.
-   Implements `Serializable`.
-   Extends `AbstractMap`.

It does not implement `RandomAccess`. That marker interface is used by
some List classes for efficient indexed access.

## 4. ConcurrentHashMap constructors

### 4.1 Default constructor

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();
```

-   Default initial capacity: 16.
-   Default load factor: 0.75.
-   The internal table is allocated lazily when entries are added.

### 4.2 Constructor with initial capacity

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>(20);
```

-   Initial capacity requested: 20.
-   Default load factor: 0.75.
-   The implementation chooses a suitable internal table size.

### 4.3 Constructor with capacity and load factor

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>(20, 0.80f);
```

-   Initial capacity: 20.
-   Load factor: 0.80.

### 4.4 Constructor with capacity, load factor and concurrency level

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>(20, 0.75f, 4);
```

Parameters:

-   Initial capacity: 20.
-   Load factor: 0.75.
-   Concurrency level: 4.

**Important:** In Java 8 and later, `concurrencyLevel` is mainly a
sizing hint for the initial table. It does not create a fixed number of
segments or locks.

### 4.5 Constructor using another Map

``` java
HashMap<Integer, String> source = new HashMap<>();

source.put(101, "Arun");
source.put(102, "Kumar");

ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>(source);
```

This creates a new ConcurrentHashMap containing the mappings from the
existing Map.

The source map should not be modified concurrently while it is being
copied unless it provides suitable concurrency guarantees.

## 5. Capacity, size and load factor

These three terms are different.

-   **Capacity:** Number of buckets in the internal table.
-   **Size:** Number of key-value entries currently stored.
-   **Load factor:** A value used to calculate when the table should
    grow.

For the default ConcurrentHashMap in modern Java implementations:

``` text
Initial capacity = 16
Load factor      = 0.75
Threshold        = 16 × 0.75
                 = 12
```

The threshold is used to determine when resizing is needed. The internal
implementation can use a resize threshold slightly differently from a
simple HashMap explanation, especially during initialization and
concurrent resizing.

For example, with a table of capacity 16, adding entries beyond its
resize threshold causes the table to grow.

### Traditional multiplication

``` text
       75
    ×  16
    -----
      450
    + 750
    -----
     1200
```

Since `0.75` has two digits after the decimal point:

``` text
1200 ÷ 100 = 12
```

So:

``` text
16 × 0.75 = 12
```

## 6. Internal working: hashing

To understand how ConcurrentHashMap works, learn these terms:

1.  `hashCode()`
2.  Hash spreading
3.  Bucket index
4.  Collision
5.  `equals()`
6.  CAS and bucket-level synchronization

### 6.1 What is hashCode()?

`hashCode()` is a method from the `Object` class. It returns an integer
hash code for an object.

``` java
String name = "Arun";

System.out.println(name.hashCode());
```

ConcurrentHashMap uses the key's hash code to help determine the bucket
where the entry should be stored.

### 6.2 Hash calculation

In standard Java 8+ implementations, ConcurrentHashMap spreads the hash
code so that higher bits can contribute to bucket selection.

A simplified form is:

``` java
hash = h ^ (h >>> 16);
```

The implementation also masks off a sign bit for its internal hash
representation.

Here:

-   `h` represents the key's original hash code.
-   `>>>` is the unsigned right-shift operator.
-   `^` is the bitwise XOR operator.

This helps distribute entries across buckets.

### 6.3 Bucket index

ConcurrentHashMap uses a power-of-two table capacity. A simplified
bucket-index formula is:

``` java
index = (n - 1) & hash;
```

Here:

-   `n` = current table capacity.
-   `hash` = spread hash value.
-   `&` = bitwise AND operator.

For example:

``` text
Capacity = 16
Hash     = 21
```

Calculation:

``` text
index = (16 - 1) & 21
      = 15 & 21
      = 5
```

So the entry goes into bucket index 5.

### 6.4 What is a collision?

A collision happens when different keys point to the same bucket.

Example:

``` text
Capacity = 16

Key A hash = 21
Key B hash = 37
```

Calculation:

``` text
21 & 15 = 5
37 & 15 = 5
```

Both keys point to bucket 5.

This is called a collision.

ConcurrentHashMap handles collisions using:

-   Linked list.
-   Red-Black Tree when certain conditions are met.

In standard Java 8+ implementations, treeification generally requires a
bin to reach the treeification threshold and the table capacity to be at
least 64. If the table is smaller, resizing is generally preferred.

### 6.5 Why do we need equals()?

A bucket can contain more than one entry. Java must find the correct
key.

-   `hashCode()` helps find the bucket.
-   `equals()` checks whether a key matches an existing key.

Important rules:

-   If two objects are equal according to `equals()`, they must have the
    same hash code.
-   Two objects can have the same hash code and still be unequal.

When creating a custom class for use as a key, implement `equals()` and
`hashCode()` consistently.

### 6.6 How does ConcurrentHashMap achieve thread safety?

This is one of the most important interview topics.

In modern Java 8+ implementations, ConcurrentHashMap uses a combination
of techniques:

**1. CAS (Compare-And-Swap)**

CAS is a low-level atomic operation.

It checks whether a value is still what a thread expects. If it is, the
operation updates the value atomically.

For example, when a bucket is empty, a thread can use CAS to place a new
node into that bucket without locking the entire map.

**2. Synchronization at the bucket/bin level**

If a bucket already contains entries, ConcurrentHashMap can synchronize
updates on that bin while modifying its linked list or tree.

This allows updates to different bins to proceed concurrently in many
situations.

**3. Volatile reads and writes**

The implementation uses memory-visibility mechanisms so that threads can
safely observe published table and node changes.

**Important:** Modern ConcurrentHashMap does not use the old
fixed-segment locking design.

## 7. Custom object as a ConcurrentHashMap key

``` java
import java.util.concurrent.ConcurrentHashMap;

class Temp {

    int value;

    Temp(int value) {
        this.value = value;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(value);
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Temp)) {
            return false;
        }

        Temp other = (Temp) obj;

        return this.value == other.value;
    }

    @Override
    public String toString() {
        return String.valueOf(value);
    }
}

public class ConcurrentHashMapDemo {

    public static void main(String[] args) {

        ConcurrentHashMap<Temp, String> map =
                new ConcurrentHashMap<>();

        map.put(new Temp(15), "A");
        map.put(new Temp(2), "B");
        map.put(new Temp(15), "C");

        System.out.println(map);
    }
}
```

The two `Temp(15)` objects are equal because `equals()` compares their
`value` fields.

Therefore, the second insertion replaces the first value.

The mapping for `Temp(15)` becomes:

``` text
15 = C
```

The `Temp(2)` entry remains separate.

**Important:** Never modify fields used in `hashCode()` or `equals()`
while an object is being used as a map key.

## 8. Resizing

When the number of entries exceeds the resize threshold,
ConcurrentHashMap increases its internal capacity and redistributes
entries.

In standard Java 8+ implementations, the table capacity generally
doubles.

For example:

``` text
Old capacity = 16

New capacity = 16 × 2
             = 32
```

During resizing:

1.  A larger table is created.
2.  Existing entries are transferred to the new table.
3.  Multiple threads may help with the transfer.
4.  The implementation coordinates access so that updates and transfers
    remain safe.
5.  The new table becomes the active table.

**Important:** ConcurrentHashMap supports cooperative resizing. Multiple
threads can help transfer buckets rather than requiring one thread to
perform the entire resize alone.

This is an implementation detail of standard Java 8+ ConcurrentHashMap.

## 9. Important ConcurrentHashMap methods

ConcurrentHashMap provides normal Map methods as well as atomic methods
from `ConcurrentMap` and `ConcurrentHashMap`.

  -------------------------------------------------------------------------------------
  Method                              Description             Return type
  ----------------------------------- ----------------------- -------------------------
  `put(key, value)`                   Adds or updates an      V
                                      entry                   

  `get(key)`                          Returns the value for a V
                                      key                     

  `remove(key)`                       Removes an entry        V

  `containsKey(key)`                  Checks whether key      boolean
                                      exists                  

  `containsValue(value)`              Checks whether value    boolean
                                      exists                  

  `size()`                            Returns the current     int
                                      number of entries       

  `isEmpty()`                         Checks whether map is   boolean
                                      empty                   

  `clear()`                           Removes all entries     void

  `keySet()`                          Returns a view of the   KeySetView\<K,V\>
                                      keys                    

  `values()`                          Returns a collection    Collection`<V>`{=html}
                                      view of values          

  `entrySet()`                        Returns a view of       Set\<Map.Entry\<K,V\>\>
                                      entries                 

  `putIfAbsent(key, value)`           Adds only if key is     V
                                      absent                  

  `remove(key, value)`                Removes only if key     boolean
                                      maps to the given value 

  `replace(key, value)`               Replaces value if key   V
                                      exists                  

  `replace(key, old, new)`            Replaces only if        boolean
                                      current value matches   
                                      old value               

  `computeIfAbsent(key, function)`    Computes and inserts a  V
                                      value if key is absent  

  `computeIfPresent(key, function)`   Computes a new value if V
                                      key is present          

  `compute(key, function)`            Computes a new mapping  V
                                      for a key               

  `merge(key, value, function)`       Merges a value with an  V
                                      existing mapping        
  -------------------------------------------------------------------------------------

### Example: putIfAbsent()

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(101, "Arun");

map.putIfAbsent(101, "Kumar");
map.putIfAbsent(102, "Ravi");

System.out.println(map);
```

Output:

``` text
{101=Arun, 102=Ravi}
```

The value for key 101 remains Arun because the key already exists.

### Example: replace()

``` java
map.replace(101, "Kumar");

System.out.println(map.get(101));
```

Output:

``` text
Kumar
```

### Example: computeIfAbsent()

``` java
map.computeIfAbsent(103, key -> "Value-" + key);

System.out.println(map.get(103));
```

Output:

``` text
Value-103
```

The mapping function is applied atomically for the key when the key is
absent. Keep mapping functions short and do not attempt to update other
mappings in the same map from inside the function.

## 10. Iterating ConcurrentHashMap

There are different ways to iterate through a ConcurrentHashMap.

### 10.1 Using entrySet()

``` java
for (Map.Entry<Integer, String> entry : map.entrySet()) {

    System.out.println(
        entry.getKey() + " = " + entry.getValue()
    );
}
```

### 10.2 Using keySet()

``` java
for (Integer key : map.keySet()) {

    System.out.println(key);
    System.out.println(map.get(key));
}
```

### 10.3 Using values()

``` java
for (String value : map.values()) {

    System.out.println(value);
}
```

### 10.4 Using forEach()

``` java
map.forEach((key, value) -> {

    System.out.println(key + " = " + value);

});
```

**Important: Iterators are weakly consistent.**

ConcurrentHashMap iterators:

-   Do not throw `ConcurrentModificationException` just because another
    thread modifies the map.
-   Can reflect some changes made after iteration begins.
-   Are not guaranteed to show every concurrent change.
-   Do not represent a fixed snapshot of the entire map.

## 11. HashMap vs Hashtable vs ConcurrentHashMap

This is a very important interview question.

  -------------------------------------------------------------------------
  Feature           HashMap           Hashtable         ConcurrentHashMap
  ----------------- ----------------- ----------------- -------------------
  Introduced        Java 1.2          Java 1.0          Java 1.5

  Thread safety     Not thread-safe   Synchronized      Thread-safe
                    by default        methods           

  Concurrent access Requires external Individual        Designed for
                    coordination      methods           concurrent access
                                      synchronized      

  Null key          One allowed       Not allowed       Not allowed

  Null values       Multiple allowed  Not allowed       Not allowed

  Insertion order   Not guaranteed    Not guaranteed    Not guaranteed

  Default capacity  16                11                16

  Default load      0.75              0.75              0.75
  factor                                                

  Collision         List and tree     Linked list       List and tree bins
  handling          bins in Java 8+                     in Java 8+

  Modern usage      Common            Legacy            Common for
                                                        concurrent access
  -------------------------------------------------------------------------

**Interview answer:**

HashMap is not thread-safe by default. Hashtable synchronizes its
methods, which can limit concurrency because its operations use a common
object-level lock. ConcurrentHashMap is designed for concurrent access
and uses finer-grained coordination, allowing multiple threads to
operate on different parts of the map concurrently.

## 12. ConcurrentHashMap vs synchronizedMap

Java also provides a way to create a synchronized Map using
`Collections.synchronizedMap()`.

``` java
Map<Integer, String> map =
        Collections.synchronizedMap(new HashMap<>());
```

Comparison:

  -----------------------------------------------------------------------
  Feature                 synchronizedMap         ConcurrentHashMap
  ----------------------- ----------------------- -----------------------
  Thread safety           Yes                     Yes

  Locking approach        Common wrapper-level    Finer-grained
                          lock                    coordination

  Null key                Depends on wrapped map; Not allowed
                          HashMap allows one      

  Null values             Depends on wrapped map; Not allowed
                          HashMap allows them     

  Iteration               Must manually           Weakly consistent
                          synchronize during      iterators
                          iteration               

  Concurrent performance  Can have more lock      Generally better for
                          contention              concurrent access
  -----------------------------------------------------------------------

When iterating over a synchronized map, synchronize on the map:

``` java
Map<Integer, String> map =
        Collections.synchronizedMap(new HashMap<>());

synchronized (map) {
    for (Map.Entry<Integer, String> entry : map.entrySet()) {
        System.out.println(entry.getKey() + " = " + entry.getValue());
    }
}
```

## 13. Important interview points

1.  ConcurrentHashMap is in the `java.util.concurrent` package.
2.  It implements the `ConcurrentMap` interface.
3.  It is thread-safe.
4.  Multiple threads can access and update it concurrently.
5.  Null keys are not allowed.
6.  Null values are not allowed.
7.  Duplicate keys are not allowed.
8.  Duplicate values are allowed.
9.  Insertion order is not guaranteed.
10. Default initial capacity is 16.
11. Default load factor is 0.75.
12. It uses `hashCode()` and `equals()`.
13. It handles collisions using linked lists and Red-Black Trees in
    modern implementations.
14. Java 8+ implementations use CAS and bucket-level synchronization.
15. It does not use the old fixed-segment locking design in Java 8+.
16. Iterators are weakly consistent.
17. It supports atomic operations such as `putIfAbsent()`, `compute()`
    and `merge()`.
18. Resizing can be assisted by multiple threads.
19. It is generally preferred over Hashtable for modern concurrent
    key-value storage.
20. It is not suitable when null keys or values are required.

## 14. Time complexity

For well-distributed hash codes, common operations generally have
constant-time average performance.

  ------------------------------------------------------------------------
  Operation                             Average case Notes
  --------------------- ---------------------------- ---------------------
  `put()`                                       O(1) May involve
                                                     coordination with
                                                     other threads

  `get()`                                       O(1) Usually does not
                                                     require locking

  `remove()`                                    O(1) May require bin-level
                                                     coordination

  `containsKey()`                               O(1) Uses hashing

  `containsValue()`                             O(n) May scan the table

  `size()`                            O(1) typically During concurrent
                                                     updates, result may
                                                     represent a transient
                                                     state
  ------------------------------------------------------------------------

Tree bins can provide O(log n) lookup within a heavily-collided bucket
under suitable conditions. Concurrent activity can affect observed
performance.

## 15. Important internal working flow

Remember this sequence for interviews:

``` text
       Key-value pair
              |
              v
          hashCode()
              |
              v
         Hash spreading
              |
              v
      Calculate bucket index
              |
              v
       Check target bucket
              |
       +------+------+
       |             |
       v             v
  Bucket empty   Bucket occupied
       |             |
       v             v
      CAS       Bin-level synchronization
       |             |
       |        Check key using equals()
       |             |
       |        +----+----+
       |        |         |
       |        v         v
       |    Key exists  New key
       |        |         |
       |        v         v
       |    Update      Add entry
       |        |         |
       +--------+---------+
                |
                v
        Check resize threshold
                |
                v
        Cooperative resizing
```

**My recommendation for interview preparation:** Understand sections 5,
6, 8 and 11 very clearly. Interviewers commonly ask how
ConcurrentHashMap achieves thread safety, why it does not allow null
values, how CAS works, how it differs from Hashtable, and what weakly
consistent iterators mean.
