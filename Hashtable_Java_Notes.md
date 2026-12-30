# Hashtable in Java

Simple notes for Java Collections and interview preparation.

## 1. What is Hashtable?

`Hashtable` is a Java class that stores data as **key-value pairs**.

-   Package: `java.util`
-   It implements the `Map` interface.
-   It is a legacy collection class.
-   Its methods are synchronized.
-   It uses hashing to store and find entries.

Example:

  Key   Value
  ----- -------
  101   Arun
  102   Kumar
  103   Ravi
  104   Arun

Keys must be unique, but values can be repeated.

**Interview definition:**\
Hashtable is a legacy, synchronized implementation of the `Map`
interface. It stores data as key-value pairs and uses hashing to find
entries.

## 2. Create a Hashtable

``` java
import java.util.Hashtable;

public class HashtableDemo {
    public static void main(String[] args) {
        Hashtable<Integer, String> ht = new Hashtable<>();

        ht.put(101, "Arun");
        ht.put(102, "Kumar");
        ht.put(103, "Ravi");

        System.out.println(ht);
    }
}
```

In this declaration:

``` java
Hashtable<Integer, String> ht = new Hashtable<>();
```

-   `Integer` is the key type.
-   `String` is the value type.
-   `ht` is the reference variable.
-   `new Hashtable<>()` creates the object.

The output order is not guaranteed.

## 3. Main characteristics

### 3.1 Insertion order is not preserved

Hashtable does not guarantee that entries will be returned in the order
in which they were inserted.

It places entries into buckets based on their hash values.

### 3.2 Duplicate keys are not allowed

``` java
ht.put(101, "Arun");
ht.put(101, "Kumar");
```

The second `put()` replaces the old value.

The final mapping is:

``` text
101 = Kumar
```

-   Duplicate keys: not stored as separate entries.
-   Duplicate values: allowed.

### 3.3 Different object types can be used

A Hashtable can hold different types if its generic types are declared
as `Object`.

``` java
Hashtable<Object, Object> ht = new Hashtable<>();

ht.put(101, "Arun");
ht.put("Age", 25);
ht.put(10.5, true);
```

But this will not compile with `Hashtable<Integer, String>` because that
declaration only allows Integer keys and String values.

### 3.4 Null keys and values are not allowed

``` java
Hashtable<Integer, String> ht = new Hashtable<>();

ht.put(null, "Arun"); // NullPointerException
ht.put(101, null);    // NullPointerException
```

Hashtable does not support a null key or a null value.

### 3.5 Hashtable is synchronized

Its individual methods, such as `put()`, `get()` and `remove()`, are
synchronized.

This means only one thread at a time can execute one of these
synchronized methods on the same Hashtable object.

**Important:** A sequence of multiple method calls is not automatically
one atomic operation. Use suitable synchronization when several
operations must work as one unit.

### 3.6 Interfaces

Hashtable implements:

-   `Map` - stores key-value pairs.
-   `Serializable` - supports serialization.
-   `Cloneable` - supports cloning.

It extends the older `Dictionary` class.

It does not implement `RandomAccess`. That marker interface is used by
some List classes for efficient indexed access.

## 4. Hashtable constructors

### 4.1 Default constructor

``` java
Hashtable<Integer, String> ht = new Hashtable<>();
```

-   Initial capacity: 11
-   Default load factor: 0.75

### 4.2 Constructor with initial capacity

``` java
Hashtable<Integer, String> ht = new Hashtable<>(20);
```

-   Initial capacity: 20
-   Default load factor: 0.75

### 4.3 Constructor with capacity and load factor

``` java
Hashtable<Integer, String> ht =
        new Hashtable<>(20, 0.80f);
```

-   Initial capacity: 20
-   Load factor: 0.80

### 4.4 Constructor using another Map

``` java
Hashtable<Integer, String> first = new Hashtable<>();
first.put(101, "Arun");
first.put(102, "Kumar");

Hashtable<Integer, String> second = new Hashtable<>(first);
```

This creates a new Hashtable containing the mappings from the existing
Map.

## 5. Capacity, size and load factor

These three terms are different.

-   **Capacity:** Number of buckets in the internal table.
-   **Size:** Number of key-value entries currently stored.
-   **Load factor:** A value used to calculate when the table should
    grow.

For the default Hashtable:

``` text
Initial capacity = 11
Load factor      = 0.75
Threshold        = 11 × 0.75 = 8.25
Integer threshold = 8
```

The threshold is the entry count that triggers resizing when it is
exceeded.

For example, after the ninth entry is added, the default Hashtable needs
to resize.

### Traditional multiplication

``` text
       75
    ×  11
    -----
       75
    + 750
    -----
      825
```

Since `0.75` has two digits after the decimal point:

``` text
825 ÷ 100 = 8.25
```

So, `11 × 0.75 = 8.25`.

## 6. Internal working: hashing

To understand how Hashtable works, learn these terms:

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

Hashtable uses the key's hash code as part of finding the bucket for an
entry.

### 6.2 Bucket index

For a simple example, assume:

-   Table capacity = 11
-   Key hash code = 15

A simplified calculation is:

``` text
15 % 11 = 4
```

So the entry goes to bucket index 4.

Another example:

``` text
23 % 11 = 1
```

So the entry goes to bucket index 1.

This is a simplified explanation. The actual Hashtable implementation
makes the hash non-negative and calculates the bucket index using the
table length.

### 6.3 What is a collision?

A collision happens when different keys point to the same bucket.

Example:

``` text
Key A: hash code 15
Key B: hash code 26

15 % 11 = 4
26 % 11 = 4
```

Both keys point to bucket 4. This is a collision.

Hashtable handles collisions by keeping multiple entries in the same
bucket using a linked structure.

### 6.4 Why do we need equals()?

A bucket can contain more than one entry. Java must find the correct
key.

-   `hashCode()` helps find the bucket.
-   `equals()` checks whether a key matches an existing key.

Important rule:

-   If two objects are equal according to `equals()`, they must have the
    same hash code.
-   Two objects can have the same hash code and still be unequal.

When creating a custom class for use as a key, implement `equals()` and
`hashCode()` consistently.

## 7. Custom object as a Hashtable key

``` java
import java.util.Hashtable;
import java.util.Objects;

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

public class HashtableDemo {
    public static void main(String[] args) {
        Hashtable<Temp, String> ht = new Hashtable<>();

        ht.put(new Temp(15), "A");
        ht.put(new Temp(2), "B");
        ht.put(new Temp(15), "C");

        System.out.println(ht);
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

## 8. Resizing

When the number of entries exceeds the threshold, Hashtable increases
its internal capacity and redistributes the entries.

In the standard Java Hashtable implementation, the new capacity is:

``` text
New capacity = Old capacity × 2 + 1
```

For example:

``` text
Old capacity = 11
New capacity = 11 × 2 + 1
             = 23
```

This is an implementation detail of Hashtable, not a rule for every Map
implementation.

## 9. Important Hashtable methods

  Method                      Purpose
  --------------------------- ---------------------------------------
  `put(key, value)`           Add or update an entry
  `get(key)`                  Get the value for a key
  `remove(key)`               Remove an entry
  `containsKey(key)`          Check whether a key exists
  `containsValue(value)`      Check whether a value exists
  `size()`                    Return the number of entries
  `isEmpty()`                 Check whether the Hashtable is empty
  `clear()`                   Remove all entries
  `putAll(map)`               Copy entries from another Map
  `putIfAbsent(key, value)`   Add a value only if the key is absent
  `replace(key, value)`       Replace an existing value
  `keys()`                    Return an Enumeration of keys
  `elements()`                Return an Enumeration of values
  `keySet()`                  Return a Set of keys
  `values()`                  Return a Collection of values
  `entrySet()`                Return a Set of key-value entries

### Example using methods

``` java
import java.util.Hashtable;

public class HashtableMethods {
    public static void main(String[] args) {
        Hashtable<Integer, String> ht = new Hashtable<>();

        ht.put(101, "Arun");
        ht.put(102, "Kumar");
        ht.put(103, "Ravi");

        System.out.println(ht.get(101));               // Arun
        System.out.println(ht.containsKey(102));       // true
        System.out.println(ht.containsValue("Ravi"));  // true
        System.out.println(ht.size());                 // 3

        ht.remove(103);
        ht.putIfAbsent(104, "Vijay");
        ht.replace(101, "Arun Kumar");

        System.out.println(ht);
    }
}
```

## 10. How to iterate through Hashtable

### Method 1: Enumeration of keys

``` java
import java.util.Enumeration;

Enumeration<Integer> e = ht.keys();

while (e.hasMoreElements()) {
    Integer key = e.nextElement();
    System.out.println(key);
}
```

### Method 2: Enumeration of values

``` java
Enumeration<String> e = ht.elements();

while (e.hasMoreElements()) {
    System.out.println(e.nextElement());
}
```

### Method 3: Using keySet()

``` java
for (Integer key : ht.keySet()) {
    System.out.println(key + " = " + ht.get(key));
}
```

### Method 4: Using entrySet()

This is useful when you need both key and value.

``` java
for (Map.Entry<Integer, String> entry : ht.entrySet()) {
    System.out.println(
        entry.getKey() + " = " + entry.getValue()
    );
}
```

Add `import java.util.Map;` when using `Map.Entry`.

## 11. Hashtable vs HashMap vs ConcurrentHashMap

  -------------------------------------------------------------------------
  Feature           Hashtable         HashMap           ConcurrentHashMap
  ----------------- ----------------- ----------------- -------------------
  Thread safety     Synchronized      Not synchronized  Thread-safe
                    methods                             concurrent
                                                        operations

  Null key          Not allowed       One allowed       Not allowed

  Null values       Not allowed       Allowed           Not allowed

  Insertion order   Not guaranteed    Not guaranteed    Not guaranteed

  Common use        Legacy code       General use       Concurrent access
                                      without built-in  
                                      thread safety     
  -------------------------------------------------------------------------

### Which one should we use?

-   **HashMap:** Use when you do not need built-in thread safety.
-   **Hashtable:** Mostly found in older or legacy applications.
-   **ConcurrentHashMap:** Use when multiple threads need to access and
    update a Map concurrently.

For most new concurrent applications, ConcurrentHashMap is preferred
over Hashtable.

## 12. Time complexity

Typical average-case time complexity:

  Operation           Average time
  ------------------- --------------
  `put()`             O(1)
  `get()`             O(1)
  `remove()`          O(1)
  `containsKey()`     O(1)
  `containsValue()`   O(n)

These are average-case expectations. Many collisions can make operations
slower.

## 13. Interview questions

Practise answering these questions in your own words.

1.  What is Hashtable in Java?
2.  Why is Hashtable synchronized?
3.  Why does Hashtable not allow null keys and values?
4.  What is the default capacity?
5.  What is the default load factor?
6.  What is the difference between capacity and size?
7.  What is hashing?
8.  What is a hash collision?
9.  How does Hashtable handle collisions?
10. What is the difference between `hashCode()` and `equals()`?
11. Can two different objects have the same hash code?
12. What happens when we insert a duplicate key?
13. How does resizing happen?
14. What is the difference between Hashtable and HashMap?
15. Why is ConcurrentHashMap preferred for concurrent applications?

## 14. Quick revision

  Concept               Answer
  --------------------- -----------------------------
  Package               `java.util`
  Introduced            Java 1.0
  Parent class          `Dictionary`
  Main interface        `Map`
  Default capacity      11
  Default load factor   0.75
  Null key              Not allowed
  Null value            Not allowed
  Duplicate key         Old value is replaced
  Duplicate value       Allowed
  Insertion order       Not guaranteed
  Synchronized          Yes
  Collision handling    Linked entries
  Hashing methods       `hashCode()` and `equals()`
  RandomAccess          Not implemented

## 15. Important points to remember

1.  Hashtable stores data as key-value pairs.
2.  Keys must be unique.
3.  Values can be duplicated.
4.  Null keys and null values are not allowed.
5.  Insertion order is not guaranteed.
6.  Hashtable methods are synchronized.
7.  It uses `hashCode()` to help find a bucket.
8.  It uses `equals()` to identify the correct key.
9.  Different keys can have the same bucket index. This is a collision.
10. Default capacity is 11.
11. Default load factor is 0.75.
12. ConcurrentHashMap is generally preferred for new concurrent
    applications.

------------------------------------------------------------------------

**Study tip:** First understand `hashCode()`, `equals()`, collision
handling and the `%` operator. These concepts are also very important
for understanding HashMap.

Happy learning!
