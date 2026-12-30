# HashMap in Java

Simple notes for Java Collections and interview preparation.

## 1. What is HashMap?

`HashMap` is a Java class that stores data as **key-value pairs**.

-   Package: `java.util`
-   It implements the `Map` interface.
-   It is a non-synchronized collection class.
-   It uses hashing to store and find entries.
-   It allows one null key and multiple null values.
-   It does not guarantee insertion order.

Example:

  Key   Value
  ----- -------
  101   Arun
  102   Kumar
  103   Ravi
  104   Arun

Keys must be unique, but values can be repeated.

**Interview definition:**

HashMap is a non-synchronized implementation of the `Map` interface that
stores data as key-value pairs using hashing. It allows one null key and
multiple null values and does not guarantee insertion order.

## 2. Create a HashMap

``` java
import java.util.HashMap;

public class HashMapDemo {
    public static void main(String[] args) {
        HashMap<Integer, String> hm = new HashMap<>();

        hm.put(101, "Arun");
        hm.put(102, "Kumar");
        hm.put(103, "Ravi");

        System.out.println(hm);
    }
}
```

In this declaration:

``` java
HashMap<Integer, String> hm = new HashMap<>();
```

-   `Integer` is the key type.
-   `String` is the value type.
-   `hm` is the reference variable.
-   `new HashMap<>()` creates the object.

The output order is not guaranteed.

## 3. Main characteristics

### 3.1 Insertion order is not preserved

HashMap does not guarantee that entries will be returned in the order in
which they were inserted.

It places entries into buckets based on their hash values.

If you need insertion order, use `LinkedHashMap`.

### 3.2 Duplicate keys are not allowed

``` java
hm.put(101, "Arun");
hm.put(101, "Kumar");
```

The second `put()` replaces the old value.

The final mapping is:

``` text
101 = Kumar
```

-   Duplicate keys: not stored as separate entries.
-   Duplicate values: allowed.

### 3.3 Different object types can be used

A HashMap can hold different types if its generic types are declared as
`Object`.

``` java
HashMap<Object, Object> hm = new HashMap<>();

hm.put(101, "Arun");
hm.put("Age", 25);
hm.put(10.5, true);
```

But this will not compile with `HashMap<Integer, String>` because that
declaration only allows Integer keys and String values.

### 3.4 Null keys and values are allowed

Unlike Hashtable, HashMap allows null keys and null values.

``` java
HashMap<Integer, String> hm = new HashMap<>();

hm.put(null, "Arun");
hm.put(101, null);
hm.put(102, null);
```

HashMap supports:

-   One null key.
-   Multiple null values.

Example:

``` java
hm.put(null, "Arun");
hm.put(null, "Kumar");
```

The second insertion replaces the first value.

Final mapping:

``` text
null = Kumar
```

### 3.5 HashMap is not synchronized

HashMap is not synchronized by default.

Multiple threads can access and modify the same HashMap without built-in
synchronization protection.

If multiple threads modify it concurrently, external synchronization or
a concurrent collection may be required.

For thread-safe key-value storage, consider:

``` java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();
```

**Important:** `ConcurrentHashMap` does not allow null keys or null
values.

### 3.6 Interfaces

HashMap implements:

-   `Map` - stores key-value pairs.
-   `Cloneable` - supports cloning.
-   `Serializable` - supports serialization.

It extends the `AbstractMap` class.

It does not implement `RandomAccess`. That marker interface is used by
some List classes for efficient indexed access.

## 4. HashMap constructors

### 4.1 Default constructor

``` java
HashMap<Integer, String> hm = new HashMap<>();
```

-   Initial capacity: 16 (allocated when the table is first needed).
-   Default load factor: 0.75.

### 4.2 Constructor with initial capacity

``` java
HashMap<Integer, String> hm = new HashMap<>(20);
```

-   Initial capacity: 20 (rounded up to a suitable power of two when the
    internal table is allocated).
-   Default load factor: 0.75.

### 4.3 Constructor with capacity and load factor

``` java
HashMap<Integer, String> hm =
        new HashMap<>(20, 0.80f);
```

-   Initial capacity: 20.
-   Load factor: 0.80.

### 4.4 Constructor using another Map

``` java
HashMap<Integer, String> first = new HashMap<>();

first.put(101, "Arun");
first.put(102, "Kumar");

HashMap<Integer, String> second = new HashMap<>(first);
```

This creates a new HashMap containing the mappings from the existing
Map.

## 5. Capacity, size and load factor

These three terms are different.

-   **Capacity:** Number of buckets in the internal table.
-   **Size:** Number of key-value entries currently stored.
-   **Load factor:** A value used to calculate when the table should
    grow.

For the default HashMap:

``` text
Initial capacity = 16
Load factor      = 0.75
Threshold        = 16 × 0.75
                 = 12
```

The threshold is the entry count that triggers resizing when it is
exceeded.

For example:

-   After inserting 12 entries, the table does not resize just because
    it reached 12.
-   When the 13th entry is inserted, the table resizes.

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

To understand how HashMap works, learn these terms:

1.  `hashCode()`
2.  Hash calculation
3.  Bucket index
4.  Collision
5.  `equals()`

### 6.1 What is hashCode()?

`hashCode()` is a method from the `Object` class. It returns an integer
hash code for an object.

``` java
String name = "Arun";

System.out.println(name.hashCode());
```

HashMap uses the key's hash code to determine the bucket where the entry
should be stored.

### 6.2 Hash calculation

One important difference between HashMap and Hashtable is how they
calculate the hash used internally.

HashMap uses this calculation in standard Java 8+ implementations:

``` java
hash = h ^ (h >>> 16);
```

Here:

-   `h` represents the key's original hash code.
-   `>>>` is the unsigned right-shift operator.
-   `^` is the bitwise XOR operator.

Why does HashMap do this?

It spreads the higher bits of the hash code into the lower bits to help
distribute entries across buckets.

### 6.3 Bucket index

HashMap uses this formula to calculate the bucket index:

``` java
index = (n - 1) & hash;
```

Here:

-   `n` = current capacity.
-   `hash` = spread hash value.
-   `&` = bitwise AND operator.

For example, assume:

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

**Why does HashMap use bitwise AND instead of modulo?**

Because HashMap maintains its table capacity as a power of two.

For power-of-two capacities, the expression:

``` text
(n - 1) & hash
```

is equivalent to:

``` text
hash % n
```

for non-negative hash values.

This allows efficient bucket-index calculation.

### 6.4 What is a collision?

A collision happens when different keys point to the same bucket.

Example:

Assume:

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

HashMap handles collisions using:

-   Linked list.
-   Red-Black Tree (when certain conditions are met).

**Linked list:**

When multiple entries point to the same bucket, they can be stored in a
linked structure.

**Red-Black Tree:**

When the collision chain becomes sufficiently large, HashMap can convert
the linked list into a Red-Black Tree.

In standard Java 8+ implementations, treeification generally requires:

-   Bin size reaching at least 8 entries.
-   Table capacity being at least 64.

If the table capacity is smaller than 64, HashMap generally resizes
instead of treeifying.

This improves lookup performance in heavily-collided buckets.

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

## 7. Custom object as a HashMap key

``` java
import java.util.HashMap;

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

public class HashMapDemo {

    public static void main(String[] args) {

        HashMap<Temp, String> hm = new HashMap<>();

        hm.put(new Temp(15), "A");
        hm.put(new Temp(2), "B");
        hm.put(new Temp(15), "C");

        System.out.println(hm);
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
while an object is being used as a HashMap key. Doing so can make the
entry difficult to find or remove.

## 8. Resizing

When the number of entries exceeds the threshold, HashMap increases its
internal capacity and redistributes the entries.

In the standard Java 8+ HashMap implementation, the new capacity is:

``` text
New capacity = Old capacity × 2
```

For example:

``` text
Old capacity = 16

New capacity = 16 × 2
             = 32
```

Another example:

``` text
Old capacity = 32

New capacity = 32 × 2
             = 64
```

During resizing:

1.  A new internal bucket array is created.
2.  Existing entries are redistributed into the new buckets.
3.  Their bucket positions are recalculated.
4.  The old table is replaced by the new table.

**Note:** This is an implementation detail of standard HashMap, not a
rule for every Map implementation.

## 9. Important HashMap methods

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

  `size()`                            Returns number of       int
                                      entries                 

  `isEmpty()`                         Checks whether map is   boolean
                                      empty                   

  `clear()`                           Removes all entries     void

  `keySet()`                          Returns all keys        Set`<K>`{=html}

  `values()`                          Returns all values      Collection`<V>`{=html}

  `entrySet()`                        Returns all key-value   Set\<Map.Entry\<K,V\>\>
                                      entries                 

  `getOrDefault(key, defaultValue)`   Returns value or        V
                                      default                 

  `putIfAbsent(key, value)`           Adds only if key is     V
                                      absent or mapped to     
                                      null                    

  `replace(key, value)`               Replaces an existing    V
                                      mapping                 

  `computeIfAbsent(key, function)`    Computes value if       V
                                      absent or mapped to     
                                      null                    

  `merge(key, value, function)`       Merges a value with an  V
                                      existing mapping        
  -------------------------------------------------------------------------------------

Example:

``` java
HashMap<Integer, String> hm = new HashMap<>();

hm.put(101, "Arun");
hm.put(102, "Kumar");

System.out.println(hm.get(101));

System.out.println(hm.containsKey(102));

System.out.println(hm.size());

System.out.println(hm.keySet());

System.out.println(hm.values());
```

## 10. Iterating HashMap

There are different ways to iterate through a HashMap.

### 10.1 Using entrySet()

Recommended when you need both keys and values.

``` java
for (Map.Entry<Integer, String> entry : hm.entrySet()) {

    System.out.println(
        entry.getKey() + " = " + entry.getValue()
    );
}
```

### 10.2 Using keySet()

When you need only keys or want to retrieve values using keys.

``` java
for (Integer key : hm.keySet()) {

    System.out.println(key);
    System.out.println(hm.get(key));
}
```

### 10.3 Using values()

When you need only values.

``` java
for (String value : hm.values()) {

    System.out.println(value);
}
```

### 10.4 Using forEach()

Using Java 8 Lambda:

``` java
hm.forEach((key, value) -> {

    System.out.println(key + " = " + value);

});
```

## 11. HashMap vs Hashtable

This is a very important interview question.

  -----------------------------------------------------------------------
  Feature                 HashMap                 Hashtable
  ----------------------- ----------------------- -----------------------
  Introduced              Java 1.2                Java 1.0

  Synchronization         Not synchronized        Synchronized methods

  Thread safety           Not thread-safe by      Individual methods are
                          default                 synchronized

  Null key                One allowed             Not allowed

  Null values             Multiple allowed        Not allowed

  Insertion order         Not guaranteed          Not guaranteed

  Performance             Generally faster in     Synchronization adds
                          single-threaded use     overhead

  Internal structure      Array + linked list +   Array + linked list
                          Red-Black Tree          

  Default capacity        16                      11

  Default load factor     0.75                    0.75

  Resizing                Old capacity × 2        Old capacity × 2 + 1

  Parent class            AbstractMap             Dictionary

  Modern usage            Commonly used           Legacy class
  -----------------------------------------------------------------------

**Interview answer:**

HashMap is generally preferred over Hashtable because it is not
synchronized and supports null keys and values. For concurrent access,
ConcurrentHashMap is usually a better choice than Hashtable.

## 12. HashMap vs LinkedHashMap vs TreeMap

  -----------------------------------------------------------------------
  Feature           HashMap           LinkedHashMap     TreeMap
  ----------------- ----------------- ----------------- -----------------
  Ordering          No guarantee      Insertion order   Sorted order
                                      by default        

  Null key          One allowed       One allowed       Generally not
                                                        allowed with
                                                        natural ordering

  Null values       Allowed           Allowed           Allowed

  Performance       O(1) average for  O(1) average for  O(log n) for
                    get/put           get/put           get/put

  Internal          Hash table        Hash table +      Red-Black Tree
  structure                           linked list       

  Use case          General key-value Maintain          Sorted keys
                    storage           insertion order   
  -----------------------------------------------------------------------

## 13. Important interview points

1.  HashMap implements the Map interface.
2.  HashMap does not maintain insertion order.
3.  Duplicate keys are not allowed.
4.  Duplicate values are allowed.
5.  One null key is allowed.
6.  Multiple null values are allowed.
7.  HashMap is not synchronized.
8.  Default capacity is 16.
9.  Default load factor is 0.75.
10. HashMap uses `hashCode()` and `equals()`.
11. HashMap handles collisions using linked lists and Red-Black Trees.
12. HashMap uses bitwise AND to calculate bucket indexes.
13. HashMap resizes when its threshold is exceeded.
14. HashMap uses a power-of-two table capacity.
15. Custom objects used as keys should correctly override `hashCode()`
    and `equals()`.

## 14. Time complexity

  Operation             Average case   Worst case
  ------------------- -------------- ------------
  `put()`                       O(1)         O(n)
  `get()`                       O(1)         O(n)
  `remove()`                    O(1)         O(n)
  `containsKey()`               O(1)         O(n)
  `containsValue()`             O(n)         O(n)

With well-distributed hashes, HashMap operations are generally O(1) on
average. Tree bins can improve heavily-collided bucket operations to
O(log n) under suitable conditions.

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
Check existing key using equals()
      |
      +----------------------+
      |                      |
      v                      v
  Key exists           Key doesn't exist
      |                      |
      v                      v
 Replace value          Add new entry
      |                      |
      +-----------+----------+
                  |
                  v
      Check resizing threshold
```

**My recommendation for interview preparation:** Understand sections 5,
6, 7 and 8 very clearly. Interviewers commonly ask about capacity, load
factor, hash calculation, collision handling, `hashCode()` vs
`equals()`, and resizing.
