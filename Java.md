*Q1. JVM memory model and garbage collection. What are the heap regions (young: eden and survivor; old; metaspace), the stack, and where do objects, class metadata and thread stacks live? How do G1, ZGC and Parallel GC differ (pause goals, throughput), what causes OutOfMemoryError variants (heap, metaspace, GC overhead), and how do you diagnose one with heap dumps and GC logs?*

## JVM Memory Model and Garbage Collection

The **JVM (Java Virtual Machine)** manages memory through different runtime data areas. These areas store objects, class information, method execution data, and thread-specific information.

### 1. JVM Memory Areas

**1. Heap Memory**
- Heap is the main memory area where Java objects and arrays are stored.
- It is shared among all threads.
- Garbage Collector (GC) manages heap memory by removing unreachable objects.
- It is divided into:

  - **Young Generation:** Newly created objects are allocated here.
    - **Eden Space:** Most new objects are created here.
    - **Survivor Spaces (S0 and S1):** Objects that survive garbage collection are moved between survivor spaces.
  - **Old Generation:** Objects that survive multiple garbage collection cycles are promoted here.

**2. Metaspace**
- Stores class metadata, method metadata, and runtime class information.
- Uses native memory rather than the Java heap.
- It replaced PermGen in Java 8.

**3. Stack Memory**
- Each thread has its own stack.
- Stores method calls, local variables, references, and intermediate calculations.
- Each method call creates a stack frame, which is removed when the method finishes.
- Stack memory is automatically managed.

**4. PC Register and Native Method Stack**
- **PC Register:** Each thread has its own program counter that tracks the current JVM instruction.
- **Native Method Stack:** Supports execution of native methods written in languages such as C and C++.

**Where does everything live?**
- Objects and arrays → Heap.
- Class metadata → Metaspace.
- Method execution frames and local variables → Thread Stack.
- Object references → Usually stored in stack frames or other heap objects, depending on where they are declared.

### 2. Garbage Collection Algorithms

Garbage Collection automatically identifies and removes objects that are no longer reachable.

**1. G1 GC (Garbage First)**
- Divides the heap into multiple regions instead of fixed contiguous generations.
- Prioritizes regions containing the most garbage.
- Provides predictable pause-time goals.
- Suitable for large heaps and general-purpose applications.
- Default GC in modern Java versions.

**2. ZGC (Z Garbage Collector)**
- Designed for extremely low-latency applications.
- Performs most garbage collection work concurrently with application threads.
- Provides very short pause times, generally in milliseconds or sub-millisecond ranges depending on the workload and configuration.
- Suitable for applications requiring minimal application pauses.

**3. Parallel GC**
- Uses multiple threads for garbage collection.
- Focuses on maximum application throughput rather than minimizing pause times.
- Can cause longer stop-the-world pauses.
- Suitable for applications where throughput is more important than response latency.

**Quick Comparison:**

| Collector | Main Focus | Pause Time |
|---|---|---|
| G1 GC | Balanced performance | Predictable goals |
| ZGC | Low latency | Very low |
| Parallel GC | High throughput | Relatively high |

### 3. OutOfMemoryError (OOME)

OutOfMemoryError occurs when the JVM cannot allocate the required memory.

Common types:

**1. Java Heap Space**
- Occurs when the heap runs out of available memory.
- Common causes include memory leaks, excessive object creation, and large collections.

**2. Metaspace**
- Occurs when the JVM cannot allocate more memory for class metadata.
- Common causes include excessive class loading and classloader memory leaks.

**3. GC Overhead Limit Exceeded**
- Occurs when the JVM spends almost all its time performing garbage collection but recovers very little memory.
- Usually indicates insufficient heap memory or excessive object retention.

**4. Unable to Create New Native Thread**
- Occurs when the operating system or JVM cannot create additional threads due to resource limitations.

### 4. How to Diagnose Memory Issues?

I would follow these steps:

1. **Check GC Logs:** Analyze garbage collection frequency, pause times, heap usage, and whether memory is being reclaimed.
2. **Take a Heap Dump:** Capture the JVM heap when the issue occurs.
3. **Analyze Heap Dump:** Use tools such as Eclipse MAT or VisualVM to identify memory leaks, retained objects, and objects consuming excessive memory.
4. **Monitor JVM Metrics:** Check heap usage, metaspace, thread count, and GC activity using JConsole, VisualVM, or Java Flight Recorder.
5. **Fix the Root Cause:** Remove unnecessary object references, optimize object creation, fix memory leaks, or adjust JVM memory settings.

Useful JVM commands:

- `jcmd <pid> GC.heap_dump heapdump.hprof` – Generates a heap dump.
- `jcmd <pid> GC.class_histogram` – Shows object counts and memory usage by class.
- `jcmd <pid> VM.flags` – Displays JVM flags.

**Conclusion:** The JVM manages memory through heap, stack, and metaspace. Garbage collectors such as G1, ZGC, and Parallel GC optimize memory management differently depending on latency and throughput requirements. Heap dumps and GC logs help identify and resolve memory-related problems.

*Q2. equals, hashCode and HashMap internals. What is the contract between equals and hashCode, and what breaks if you override one without the other or use mutable fields as keys? How does HashMap work (buckets, load factor, resize, treeification at 8 collisions), and why is it not thread-safe?*

## equals(), hashCode() and HashMap Internals

### 1. equals() and hashCode() Contract

In Java, `equals()` and `hashCode()` are methods inherited from the `Object` class. They are used to compare objects and determine their logical equality.

**equals():**
- Checks whether two objects are logically equal.
- By default, it compares object references.
- We override it when we want to compare objects based on their field values.

**hashCode():**
- Returns an integer hash value representing an object.
- Used by hash-based collections such as HashMap and HashSet to determine where an object should be stored.

**Contract between equals() and hashCode():**

1. If two objects are equal according to `equals()`, they must have the same `hashCode()`.
2. If two objects have the same hashCode, they are not necessarily equal.
3. If we override `equals()`, we should also override `hashCode()`.

**What happens if we override only one?**

- If we override only `equals()`, two logically equal objects might have different hash codes. HashMap may store them in different buckets, causing duplicate logical keys.
- If we override only `hashCode()`, different objects with the same hash code can still coexist because `equals()` determines actual equality.

### 2. Mutable Objects as HashMap Keys

Using mutable fields in `hashCode()` or `equals()` for HashMap keys can cause problems.

For example, if we insert an object as a key and later modify a field used to calculate its hashCode, its new hash code may point to a different bucket.

As a result, HashMap may not be able to find the object using `get()` or `remove()`, even though the object is still present in the map.

**Best Practice:** Use immutable objects as HashMap keys whenever possible.

### 3. How HashMap Works Internally

HashMap stores data in key-value pairs using an internal array called a bucket array.

The basic working process:

1. When we insert a key-value pair using `put()`, HashMap calculates the key's `hashCode()`.
2. It applies a hash-spreading function to improve hash distribution.
3. It calculates the bucket index using the hash and array capacity.
4. If the bucket is empty, the entry is stored there.
5. If the bucket already contains entries, HashMap uses `equals()` to check whether the key already exists.
6. If the key exists, its value is updated; otherwise, the new entry is added to that bucket.

**Collision:** When two different keys map to the same bucket index, it is called a hash collision.

HashMap handles collisions using linked lists and, when necessary, balanced Red-Black Trees.

### 4. Load Factor and Resizing

- Default initial capacity: 16.
- Default load factor: 0.75.
- Default resize threshold: 16 × 0.75 = 12.

When the number of entries exceeds the threshold, HashMap increases its capacity, generally doubling it.

For example:
- Initial capacity = 16.
- Threshold = 12.
- When the 13th entry is inserted, resizing occurs.
- New capacity = 32.
- New threshold = 24.

Resizing redistributes entries into the new bucket array.

### 5. Treeification at 8 Collisions

When too many entries exist in the same bucket, HashMap can convert its linked list into a Red-Black Tree to improve lookup performance.

Important conditions in modern Java HashMap:

- Treeification threshold = 8.
- Minimum capacity for treeification = 64.
- If capacity is below 64, HashMap generally resizes instead of treeifying.

**Performance:**
- Average lookup: O(1).
- Worst-case lookup with a linked-list bucket: O(n).
- Tree-based bucket lookup: O(log n), assuming suitable hash distribution and comparison behavior.

### 6. Why HashMap Is Not Thread-Safe

HashMap is not thread-safe because it does not provide synchronization for concurrent modifications.

If multiple threads modify the same HashMap simultaneously:
- Updates can overwrite each other.
- Data consistency is not guaranteed.
- Concurrent reads and writes can produce unpredictable results.

**Solutions:**

1. `Collections.synchronizedMap()` – Provides synchronized access to the map.
2. `ConcurrentHashMap` – Designed for concurrent access and provides better scalability for multithreaded applications.

### Interview Conclusion

HashMap uses `hashCode()` to identify a bucket and `equals()` to identify the actual key. It handles collisions through linked lists and Red-Black Trees, resizes based on its load factor, and is not thread-safe. Therefore, we should use immutable keys and ConcurrentHashMap when concurrent access is required.

*Q3. Collections framework in depth. Compare ArrayList vs LinkedList, HashMap vs LinkedHashMap vs TreeMap, and HashSet vs TreeSet in terms of complexity and ordering. What is fail-fast vs fail-safe iteration (ConcurrentModificationException), and how do Collections.unmodifiableList and List.of differ in immutability?*

## Java Collections Framework in Depth

The Java Collections Framework provides interfaces and classes to store, manipulate, and process groups of objects. It includes List, Set, Queue, and Map implementations.

### 1. ArrayList vs LinkedList

Both implement the List interface, but their internal data structures are different.

**ArrayList:**
- Uses a dynamic array internally.
- Allows duplicate elements and maintains insertion order.
- Provides fast random access using indexes.
- Insertion or deletion in the middle is generally O(n) because elements need to be shifted.

**LinkedList:**
- Uses a doubly linked list internally.
- Each node stores data and references to the previous and next nodes.
- Insertion and deletion are O(1) when the node position is already known.
- Random access is O(n) because it must traverse the list.

| Operation | ArrayList | LinkedList |
|---|---|---|
| Access by index | O(1) | O(n) |
| Search | O(n) | O(n) |
| Add at end | O(1) amortized | O(1) |
| Insert/delete at known position | O(n) | O(1) |
| Memory usage | Lower | Higher |

**Interview Tip:** ArrayList is generally preferred for most use cases because of fast random access and better memory locality. LinkedList is useful when frequent insertions or deletions occur at known positions or at the ends.

### 2. HashMap vs LinkedHashMap vs TreeMap

All three implement the Map interface but differ in ordering and internal implementation.

**HashMap:**
- Uses a hash table internally.
- Does not guarantee iteration order.
- Allows one null key and multiple null values.
- Average insertion, deletion, and lookup: O(1).

**LinkedHashMap:**
- Extends HashMap.
- Maintains insertion order by default.
- Uses a doubly linked list to maintain ordering.
- Average insertion, deletion, and lookup: O(1).
- Can also maintain access order, useful for implementing LRU caches.

**TreeMap:**
- Uses a Red-Black Tree internally.
- Maintains keys in sorted order.
- Does not allow null keys with natural ordering.
- Allows null values.
- Insertion, deletion, and lookup: O(log n).

| Feature | HashMap | LinkedHashMap | TreeMap |
|---|---|---|---|
| Internal structure | Hash table | Hash table + linked list | Red-Black Tree |
| Ordering | No guarantee | Insertion/access order | Sorted keys |
| Get | O(1) average | O(1) average | O(log n) |
| Put | O(1) average | O(1) average | O(log n) |
| Null key | One | One | Not with natural ordering |
| Performance | Fast | Slightly more overhead | Slower |

### 3. HashSet vs TreeSet

Both implement the Set interface, which does not allow duplicate elements.

**HashSet:**
- Internally uses a HashMap.
- Does not guarantee insertion or sorted order.
- Allows one null element.
- Average add, remove, and contains operations: O(1).

**TreeSet:**
- Internally uses a TreeMap.
- Stores elements in sorted order.
- Does not allow null elements with natural ordering.
- Add, remove, and contains operations: O(log n).

| Feature | HashSet | TreeSet |
|---|---|---|
| Internal structure | HashMap | TreeMap |
| Ordering | No guarantee | Sorted order |
| Duplicates | Not allowed | Not allowed |
| Add | O(1) average | O(log n) |
| Search | O(1) average | O(log n) |
| Null | One allowed | Not with natural ordering |

**Interview Tip:** Use HashSet when you need fast uniqueness checks and TreeSet when you need unique elements in sorted order.

### 4. Fail-Fast vs Fail-Safe Iteration

**Fail-Fast:**
- Iterators of collections such as ArrayList and HashMap are generally fail-fast.
- If a collection is structurally modified while iterating, except through the iterator's own supported remove operation, it may throw ConcurrentModificationException.
- It uses a modification counter called `modCount` to detect unexpected structural changes.
- It is mainly designed to detect programming errors, not to guarantee thread safety.

Example:

```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);

for (Integer num : list) {
    list.add(30); // ConcurrentModificationException
}
```

**Fail-Safe:**
- Fail-safe is an informal term, not an official Java Collections Framework iterator category.
- Such iterators can tolerate concurrent modifications without throwing ConcurrentModificationException.
- Some use a snapshot, while others provide weakly consistent iteration.

Example: CopyOnWriteArrayList uses snapshot-based iterators.

```java
List<Integer> list = new CopyOnWriteArrayList<>();

list.add(10);
list.add(20);

for (Integer num : list) {
    list.add(30); // No ConcurrentModificationException
}
```

### 5. Collections.unmodifiableList() vs List.of()

Both provide lists that cannot be structurally modified through the returned reference, but their behavior differs.

**Collections.unmodifiableList():**
- Creates an unmodifiable view of an existing list.
- Changes made to the original list are reflected in the unmodifiable view.
- Modification through the returned list throws UnsupportedOperationException.
- Allows null elements if the original list allows them.

Example:

```java
List<String> original = new ArrayList<>();
original.add("Java");

List<String> result =
    Collections.unmodifiableList(original);

original.add("Python");

System.out.println(result);
// [Java, Python]
```

**List.of():**
- Introduced in Java 9.
- Creates an unmodifiable list.
- Does not allow adding, removing, or updating elements.
- Does not allow null elements.
- Creates an independent list rather than a live view of another collection.

Example:

```java
List<String> languages =
    List.of("Java", "Python", "JavaScript");

languages.add("React"); // UnsupportedOperationException
```

**Important:** Both provide shallow immutability. If a list contains mutable objects, those objects can still be modified.

### Quick Comparison

| Feature | unmodifiableList() | List.of() |
|---|---|---|
| Modifiable through returned reference | No | No |
| Reflects original list changes | Yes | Not applicable |
| Allows null | Yes, if source allows | No |
| Live view | Yes | No |
| Introduced | Java 1.2 | Java 9 |

### Interview Conclusion

ArrayList is generally preferred for fast access, HashMap for fast key-value operations, LinkedHashMap for maintaining insertion order, and TreeMap for sorted keys. HashSet provides fast uniqueness checks, while TreeSet maintains sorted unique elements. Fail-fast iterators detect unexpected structural modifications, whereas snapshot-based iterators like CopyOnWriteArrayList tolerate concurrent changes. Finally, unmodifiableList provides a read-only view, while List.of creates an unmodifiable list that rejects null values.

*Q4. String, immutability and the string pool. Why is String immutable, how does interning work, and what is the difference between == and equals on strings? When do you use StringBuilder vs StringBuffer, and how do compact strings and text blocks (Java 15+) change things?*

## String, Immutability and String Pool in Java

### 1. Why is String Immutable in Java?

In Java, String is immutable, which means once a String object is created, its value cannot be changed.

For example:

```java
String str = "Java";
str.concat(" Developer");

System.out.println(str); // Java
```

The original String remains unchanged. The `concat()` method creates a new String instead.

**Why is String immutable?**

1. **Security:** Strings are used for sensitive information such as file paths, database URLs, and usernames. Immutability prevents unexpected modifications.
2. **Thread Safety:** Multiple threads can safely share String objects without synchronization.
3. **String Pool:** Immutability allows Java to reuse String objects safely.
4. **HashCode Caching:** Since the value cannot change, its hash code can be cached, improving performance when Strings are used as HashMap keys.

### 2. What is String Pool?

String Pool is a special storage mechanism inside the JVM heap that maintains reusable String objects.

When we create a String using a literal, Java checks whether the same String already exists in the pool.

If it exists, Java reuses the existing object. Otherwise, it creates a new pooled String.

Example:

```java
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2); // true
```

Both variables reference the same pooled String object.

However, using `new` explicitly creates a separate String object:

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1 == s2);      // false
System.out.println(s1.equals(s2)); // true
```

### 3. What is String Interning?

Interning means explicitly adding or retrieving a String from the String Pool using the `intern()` method.

Example:

```java
String s1 = new String("Java");
String s2 = s1.intern();

String s3 = "Java";

System.out.println(s2 == s3); // true
```

Here, `intern()` returns the canonical pooled String reference.

**Interview Point:** String literals are automatically interned, whereas dynamically created Strings can be explicitly interned using `intern()`.

### 4. Difference Between == and equals()

This is one of the most common Java interview questions.

**== Operator:**
- Compares object references.
- Checks whether two variables point to the same object.

**equals() Method:**
- Compares the actual content of String objects.
- Returns true when both Strings contain the same characters.

Example:

```java
String a = new String("Hello");
String b = new String("Hello");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

| Operator/Method | Comparison |
|---|---|
| == | Reference comparison |
| equals() | Content comparison |

### 5. StringBuilder vs StringBuffer

Both classes are used to create mutable Strings, meaning their contents can be modified without creating a new object for every operation.

**StringBuilder:**
- Mutable and not synchronized.
- Not thread-safe.
- Faster in single-threaded operations.
- Preferred for most String concatenation operations inside loops.

**StringBuffer:**
- Mutable and synchronized.
- Thread-safe for individual method calls.
- Generally slower due to synchronization overhead.
- Useful when multiple threads share and modify the same buffer.

Example:

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Developer");

System.out.println(sb);
// Java Developer
```

**Comparison:**

| Feature | StringBuilder | StringBuffer |
|---|---|---|
| Mutable | Yes | Yes |
| Thread-safe | No | Yes (individual methods) |
| Synchronization | No | Yes |
| Performance | Generally faster | Generally slower |
| Introduced | Java 5 | Java 1.0 |

**Interview Tip:** Use StringBuilder by default. Use StringBuffer when synchronized access to a shared buffer is required.

### 6. What are Compact Strings? (Java 9+)

Before Java 9, Java String internally used a `char[]` array, generally requiring two bytes per character.

From Java 9, Java introduced Compact Strings to reduce memory consumption.

- Uses a `byte[]` internally instead of `char[]`.
- Uses LATIN-1 encoding for characters that fit in that encoding.
- Uses UTF-16 when characters require it.
- Reduces memory usage for many common Strings.

For example, English text generally requires only one byte per character internally instead of two.

**Important:** Java still supports Unicode; characters outside the Latin-1 range are represented using UTF-16.

### 7. What are Text Blocks? (Java 15+)

Text Blocks were introduced as a standard feature in Java 15.

They allow developers to write multiline String literals without manually adding newline characters or escaping every quotation mark.

**Traditional Approach:**

```java
String json = "{\n" +
              "  \"name\": \"Dev\",\n" +
              "  \"language\": \"Java\"\n" +
              "}";
```

**Using Text Blocks:**

```java
String json = """
        {
          "name": "Dev",
          "language": "Java"
        }
        """;
```

**Advantages:**
- Improves readability.
- Makes multiline JSON, SQL queries, and HTML easier to write.
- Reduces unnecessary escape characters.
- Supports automatic indentation handling.

### Interview Conclusion

String is immutable for security, thread safety, and efficient String Pool management. The `==` operator compares references, whereas `equals()` compares content. StringBuilder is preferred for mutable, single-threaded String operations, while StringBuffer provides synchronized methods. Compact Strings reduce memory consumption, and Text Blocks simplify multiline String creation.

*Q5. Exceptions and resource handling. What is the difference between checked and unchecked exceptions, and when do you use each? How do try-with-resources and AutoCloseable work (suppressed exceptions), what are the pitfalls of catching Exception or swallowing errors, and how do you design a custom exception hierarchy for a service layer?*

## Exceptions and Resource Handling in Java

Exception handling in Java is a mechanism used to handle runtime problems and maintain the normal flow of application execution.

Java provides two main categories of exceptions: Checked and Unchecked Exceptions.

### 1. Checked vs Unchecked Exceptions

**Checked Exceptions:**
- Checked at compile time by the Java compiler.
- Must be handled using `try-catch` or declared using `throws`.
- Usually represent recoverable situations or external failures.
- Examples: IOException, SQLException, FileNotFoundException.

**Unchecked Exceptions:**
- Occur at runtime and are not enforced by the compiler.
- Handling or declaring them is optional.
- Usually represent programming mistakes or invalid application states.
- Examples: NullPointerException, IllegalArgumentException, ArithmeticException.

**Comparison:**

| Feature | Checked | Unchecked |
|---|---|---|
| Checked at | Compile time | Runtime |
| Handling mandatory | Yes | No |
| Parent class | Exception | RuntimeException |
| Common use | External/recoverable failures | Programming errors |
| Examples | IOException | NullPointerException |

**When to use each?**

- Use checked exceptions when the caller is expected to handle or recover from a specific failure.
- Use unchecked exceptions when the failure indicates invalid input, programming mistakes, or violated application rules.

### 2. Try-with-Resources and AutoCloseable

Try-with-resources was introduced in Java 7 to automatically close resources after their usage.

It works with classes that implement the `AutoCloseable` interface.

Examples include:
- FileInputStream
- BufferedReader
- Connection
- PreparedStatement

**Traditional Approach:**

```java
BufferedReader reader = null;

try {
    reader = new BufferedReader(
        new FileReader("data.txt")
    );

    System.out.println(reader.readLine());

} finally {
    if (reader != null) {
        reader.close();
    }
}
```

**Using Try-with-Resources:**

```java
try (BufferedReader reader =
         new BufferedReader(new FileReader("data.txt"))) {

    System.out.println(reader.readLine());

} catch (IOException e) {
    e.printStackTrace();
}
```

Java automatically calls the `close()` method when execution leaves the try block, even if an exception occurs.

**What is AutoCloseable?**

It is an interface that provides a `close()` method, allowing resources to be automatically closed.

```java
public interface AutoCloseable {
    void close() throws Exception;
}
```

### 3. What are Suppressed Exceptions?

Suppressed exceptions occur when an exception is thrown inside the try block and another exception occurs while closing the resource.

In try-with-resources:

- The original exception from the try block remains the primary exception.
- The exception thrown during resource closing is attached as a suppressed exception.
- We can retrieve suppressed exceptions using `getSuppressed()`.

Example:

```java
try (MyResource resource = new MyResource()) {
    throw new RuntimeException("Main Exception");

} catch (Exception e) {

    System.out.println(e.getMessage());

    for (Throwable suppressed : e.getSuppressed()) {
        System.out.println(suppressed.getMessage());
    }
}
```

This prevents the original exception from being lost when resource cleanup also fails.

### 4. Why Should We Avoid Catching Exception or Swallowing Errors?

**Catching Exception:**

```java
try {
    processPayment();

} catch (Exception e) {
    System.out.println("Something went wrong");
}
```

Problems:
- Catches more exceptions than necessary.
- Makes debugging difficult.
- Can hide unexpected application failures.
- May prevent proper error handling at higher layers.

**Swallowing Exceptions:**

Swallowing means catching an exception without logging, rethrowing, or handling it properly.

```java
try {
    saveUser();

} catch (Exception e) {
    // Nothing happens
}
```

This is dangerous because the application may continue running with inconsistent data or an incomplete operation.

**Best Practices:**
1. Catch specific exceptions whenever possible.
2. Log meaningful error information.
3. Preserve the original exception as the cause when wrapping it.
4. Never silently ignore unexpected exceptions.
5. Avoid catching serious JVM errors such as OutOfMemoryError or StackOverflowError unless there is a very specific recovery strategy.

### 5. Designing a Custom Exception Hierarchy for a Service Layer

In real-world applications, we create custom exceptions to represent business-related failures clearly.

For example, in a user management service:

**Base Exception:**

```java
public class ServiceException extends RuntimeException {

    public ServiceException(String message) {
        super(message);
    }

    public ServiceException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

**Custom Exceptions:**

```java
public class UserNotFoundException
        extends ServiceException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

```java
public class DuplicateUserException
        extends ServiceException {

    public DuplicateUserException(String message) {
        super(message);
    }
}
```

**Using Them in Service Layer:**

```java
public User getUserById(Long id) {

    return userRepository.findById(id)
        .orElseThrow(() ->
            new UserNotFoundException(
                "User not found with ID: " + id
            )
        );
}
```

**How I would structure exceptions:**

- `ServiceException` – Common parent exception.
- `UserNotFoundException` – User does not exist.
- `DuplicateUserException` – User already exists.
- `BusinessRuleException` – Business validation failed.
- `ExternalServiceException` – Third-party service failure.

The controller or global exception handler can catch these exceptions and convert them into appropriate HTTP responses.

For example:
- UserNotFoundException → HTTP 404.
- DuplicateUserException → HTTP 409.
- BusinessRuleException → HTTP 400.
- Unexpected exceptions → HTTP 500.

### Interview Conclusion

Checked exceptions are enforced at compile time, whereas unchecked exceptions occur at runtime. Try-with-resources automatically closes resources implementing AutoCloseable and preserves secondary cleanup failures as suppressed exceptions. In real-world applications, I prefer specific exception handling, meaningful logging, and custom unchecked exception hierarchies to represent business failures clearly and maintain separation between service and controller layers.

*Q6. Multithreading fundamentals. What do synchronized, volatile and the happens-before relationship guarantee? Explain race conditions, deadlock, starvation, the difference between wait/notify and Lock/Condition, and why volatile doesn't make count++ atomic (AtomicInteger, CAS).*

## Multithreading Fundamentals in Java

Multithreading allows multiple threads to execute concurrently within a single application. It improves responsiveness and resource utilization but introduces challenges such as race conditions, deadlocks, and synchronization issues.

### 1. What is synchronized?

`synchronized` is a Java keyword used to control access to shared resources by multiple threads.

It ensures that only one thread at a time can execute a synchronized block or method protected by the same monitor lock.

**Example:**

```java
public class Counter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

**Guarantees:**
- Mutual exclusion: Only one thread can hold the same monitor lock at a time.
- Visibility: Changes made by one thread become visible to another thread acquiring the same lock afterward.
- Prevents race conditions when all relevant accesses use the same synchronization mechanism.

### 2. What is volatile?

`volatile` is a keyword used to ensure visibility of shared variables across multiple threads.

When one thread updates a volatile variable, other threads reading that variable see the latest visible value.

**Example:**

```java
private volatile boolean running = true;

public void stop() {
    running = false;
}
```

If one thread is continuously checking `running`, it can observe when another thread changes it to false.

**Important:** Volatile guarantees visibility and ordering, but it does not guarantee atomicity for compound operations.

### 3. What is Happens-Before?

Happens-before is a Java Memory Model rule that guarantees visibility and ordering of operations between threads.

If operation A happens-before operation B, then the effects of A are visible to B.

Common happens-before relationships:

1. **Program Order:** Operations within a single thread follow program order.
2. **Monitor Lock:** Unlocking a synchronized block happens-before another thread subsequently locks the same monitor.
3. **Volatile:** Writing to a volatile variable happens-before a subsequent read of that variable.
4. **Thread Start:** Calling `start()` on a thread happens-before its execution begins.
5. **Thread Join:** A thread completing its execution happens-before another thread successfully returns from `join()` on it.

### 4. What is a Race Condition?

A race condition occurs when multiple threads access and modify shared data concurrently, and the final result depends on their execution timing.

Example:

```java
class Counter {
    int count = 0;

    public void increment() {
        count++;
    }
}
```

If two threads execute `increment()` simultaneously, both might read the same value and overwrite each other's updates.

This can produce an incorrect final count.

**Solution:** Use synchronized, Lock, or AtomicInteger depending on the requirement.

### 5. What is Deadlock?

Deadlock occurs when two or more threads wait indefinitely for locks held by each other.

Example:

- Thread 1 holds Lock A and waits for Lock B.
- Thread 2 holds Lock B and waits for Lock A.
- Neither thread can proceed.

**Prevention:**
- Always acquire locks in a consistent order.
- Avoid unnecessary nested locks.
- Use tryLock() with a timeout where appropriate.
- Keep synchronized blocks small.

### 6. What is Starvation?

Starvation occurs when a thread continuously waits for CPU time or a required resource because other threads repeatedly get priority.

For example, a low-priority thread might not get enough execution time when higher-priority threads continuously execute.

**Prevention:**
- Use fair locks when appropriate.
- Avoid excessive thread priorities.
- Design balanced resource allocation.

### 7. wait()/notify() vs Lock/Condition

Both mechanisms allow threads to coordinate their execution.

**wait() and notify():**
- Methods of the Object class.
- Must be called while holding the object's monitor lock.
- `wait()` releases the monitor and suspends the current thread.
- `notify()` wakes one waiting thread.
- `notifyAll()` wakes all waiting threads.
- After notification, the awakened thread must reacquire the monitor.

Example:

```java
synchronized (lock) {
    while (!condition) {
        lock.wait();
    }

    // Perform operation
}
```

**Lock and Condition:**
- `Lock` provides explicit locking.
- `Condition` provides thread coordination similar to wait/notify.
- Supports multiple condition variables for one lock.
- Provides methods such as `await()`, `signal()`, and `signalAll()`.
- ReentrantLock also supports tryLock(), interruptible locking, and optional fairness.

Example:

```java
Lock lock = new ReentrantLock();
Condition condition = lock.newCondition();

lock.lock();

try {
    while (!conditionSatisfied) {
        condition.await();
    }

    // Perform operation

} finally {
    lock.unlock();
}
```

**Comparison:**

| Feature | wait()/notify() | Lock/Condition |
|---|---|---|
| Mechanism | Object monitor | Explicit Lock |
| Lock handling | Automatic monitor management | Manual lock/unlock |
| Multiple conditions | One wait set per object | Multiple Condition objects |
| Timeout support | Yes, with timed wait | Yes |
| tryLock() | No | Yes |
| Fairness option | No | Available with ReentrantLock |

### 8. Why Doesn't volatile Make count++ Atomic?

This is a very common interview question.

The `count++` operation is not a single atomic operation. It consists of three steps:

1. Read the current count.
2. Increment the value.
3. Write the updated value.

Two threads can read the same value simultaneously and overwrite each other's updates.

Even if count is volatile, the individual read and write operations are visible, but the entire increment operation is not atomic.

**Solution 1: AtomicInteger**

AtomicInteger provides atomic operations using CAS (Compare-And-Set).

```java
AtomicInteger count = new AtomicInteger(0);

public void increment() {
    count.incrementAndGet();
}
```

**What is CAS?**

CAS stands for Compare-And-Set.

It checks whether a variable still contains the expected value. If it does, it updates the value; otherwise, it retries or reports failure.

For example:
- Current value = 10.
- Expected value = 10.
- New value = 11.
- If the current value is still 10, the update succeeds.
- If another thread changes it first, the operation fails and can retry.

CAS is commonly used to implement lock-free concurrent operations.

### Interview Conclusion

`synchronized` provides mutual exclusion and visibility, while `volatile` provides visibility and ordering without guaranteeing atomicity. Happens-before defines visibility guarantees between threads. Race conditions occur due to unsynchronized shared access, deadlocks involve circular lock dependencies, and starvation occurs when threads cannot obtain resources. For atomic counter operations, AtomicInteger and CAS are preferred over volatile variables.

*Q7. Concurrency utilities and executors. How do ExecutorService, thread pool types and sizing (CPU-bound vs I/O-bound), Future, CompletableFuture chaining and error handling, ConcurrentHashMap and CountDownLatch work? What do virtual threads (Java 21) change, and when do they not help?*

## Concurrency Utilities and Executors in Java

Java provides concurrency utilities through the `java.util.concurrent` package. These utilities help manage threads, execute asynchronous tasks, coordinate multiple threads, and improve application performance.

### 1. What is ExecutorService?

`ExecutorService` is an interface that manages thread execution without requiring us to create and manage threads manually.

Instead of creating a new thread for every task, we submit tasks to an executor, which manages a pool of reusable threads.

Example:

```java
ExecutorService executor =
    Executors.newFixedThreadPool(3);

executor.submit(() -> {
    System.out.println("Task executed by: "
        + Thread.currentThread().getName());
});

executor.shutdown();
```

**Advantages:**
- Reuses existing threads.
- Reduces thread creation overhead.
- Controls the number of concurrent tasks.
- Provides task submission and lifecycle management.

### 2. Types of Thread Pools

Java provides different types of thread pools.

**1. FixedThreadPool**
- Maintains a fixed number of threads.
- If all threads are busy, additional tasks wait in a queue.
- Suitable for controlling concurrency.

**2. CachedThreadPool**
- Creates new threads when required.
- Reuses previously created idle threads.
- Suitable for short-lived asynchronous tasks.
- Can create a very large number of threads under heavy load.

**3. SingleThreadExecutor**
- Executes tasks using a single worker thread.
- Maintains task execution order.
- Useful when tasks must execute sequentially.

**4. ScheduledThreadPool**
- Executes tasks after a delay or repeatedly at fixed intervals.
- Useful for scheduled background operations.

### 3. Thread Pool Sizing: CPU-Bound vs I/O-Bound

Thread pool size depends on the type of workload.

**CPU-Bound Tasks:**
- Tasks require heavy CPU computation.
- Examples: Image processing, mathematical calculations.
- Recommended starting point: Number of CPU cores or cores + 1.

**I/O-Bound Tasks:**
- Tasks spend significant time waiting for external operations.
- Examples: Database queries, HTTP requests, file operations.
- Can benefit from more threads than CPU cores because threads spend time waiting.

A common starting-point formula is:

`Threads = CPU Cores × (1 + Waiting Time / CPU Time)`

This is only a heuristic. Actual sizing should be based on workload testing, memory usage, downstream capacity, and latency requirements.

### 4. What is Future?

`Future` represents the result of an asynchronous computation that may complete in the future.

It allows us to:
- Check whether a task is completed.
- Retrieve the result using `get()`.
- Cancel a task.
- Check whether a task was cancelled.

Example:

```java
ExecutorService executor =
    Executors.newSingleThreadExecutor();

Future<Integer> future = executor.submit(() -> {
    return 10 + 20;
});

Integer result = future.get();

System.out.println(result); // 30

executor.shutdown();
```

**Limitation:** `Future.get()` blocks the calling thread until the result becomes available. Traditional Future also does not provide convenient task chaining.

### 5. What is CompletableFuture?

`CompletableFuture` was introduced in Java 8. It supports asynchronous programming, task chaining, combining results, and exception handling.

Unlike traditional Future, it allows us to define what should happen after a task completes without manually blocking the calling thread.

**Example:**

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Java")

        .thenApply(name -> name + " Developer")

        .thenApply(String::toUpperCase);

future.thenAccept(System.out::println);
```

Output:

`JAVA DEVELOPER`

**Important Methods:**

| Method | Purpose |
|---|---|
| supplyAsync() | Executes an asynchronous task and returns a result |
| runAsync() | Executes a task without returning a result |
| thenApply() | Transforms the previous result |
| thenAccept() | Consumes the result without returning anything |
| thenRun() | Executes another task without using the previous result |
| thenCompose() | Chains dependent asynchronous operations |
| thenCombine() | Combines results from two independent futures |
| allOf() | Waits for multiple futures to complete |
| anyOf() | Completes when any one future completes |

**Exception Handling:**

CompletableFuture provides methods to handle exceptions.

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        if (true) {
            throw new RuntimeException("Something failed");
        }
        return "Success";
    })
    .exceptionally(ex -> "Default Value");
```

Important exception-handling methods:

- `exceptionally()` – Provides a fallback result when an exception occurs.
- `handle()` – Processes both successful and exceptional results.
- `whenComplete()` – Performs an action after completion without replacing the result.

### 6. What is ConcurrentHashMap?

ConcurrentHashMap is a thread-safe implementation of the Map interface designed for concurrent access.

Unlike HashMap, it supports multiple threads reading and updating the map safely.

**How does it work?**
- Uses internal synchronization and CAS operations.
- Allows multiple threads to access different portions of the map concurrently.
- Does not lock the entire map for every operation.
- Provides better concurrency than a fully synchronized HashMap.
- Does not allow null keys or null values.

Example:

```java
ConcurrentHashMap<String, Integer> map =
    new ConcurrentHashMap<>();

map.put("Java", 10);
map.put("Python", 20);

map.putIfAbsent("Java", 30);

System.out.println(map.get("Java")); // 10
```

**Interview Tip:** ConcurrentHashMap is preferred when multiple threads need to read and update shared key-value data.

### 7. What is CountDownLatch?

CountDownLatch is a synchronization utility that allows one or more threads to wait until a specified number of operations are completed.

It maintains an internal counter.

- `countDown()` decreases the counter.
- `await()` blocks until the counter reaches zero.
- Once the counter reaches zero, waiting threads are released.
- It cannot be reset or reused.

Example:

```java
CountDownLatch latch = new CountDownLatch(3);

for (int i = 1; i <= 3; i++) {
    new Thread(() -> {
        System.out.println("Task completed");
        latch.countDown();
    }).start();
}

latch.await();

System.out.println("All tasks completed");
```

Here, the main thread waits until all three worker threads call `countDown()`.

### 8. What are Virtual Threads? (Java 21)

Virtual Threads became a standard feature in Java 21.

Traditionally, Java applications use platform threads that are closely associated with operating-system threads.

Virtual threads are lightweight threads managed by the JVM rather than being directly mapped one-to-one to OS threads.

**Advantages:**
- Much cheaper to create than platform threads.
- Supports a large number of concurrent tasks.
- Simplifies asynchronous and concurrent programming.
- Particularly useful for I/O-heavy applications.
- Allows developers to write straightforward blocking-style code.

Example:

```java
try (var executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {
        executor.submit(() -> {
            System.out.println(
                Thread.currentThread().toString()
            );
        });
    }
}
```

The executor creates a virtual thread for each submitted task.

**When Do Virtual Threads Not Help?**

1. **CPU-Bound Tasks:** They do not increase available CPU cores or make intensive calculations faster.
2. **Database Limitations:** Creating thousands of virtual threads does not increase the database connection pool capacity.
3. **External API Limits:** Rate limits and server capacity still apply.
4. **Resource Consumption:** Large numbers of concurrent tasks can still consume substantial memory and other resources.
5. **Pinning:** Certain blocking operations can pin virtual threads to carrier threads, reducing scalability. In Java 21, blocking inside `synchronized` regions is an important example.

**Interview Tip:** Virtual threads improve scalability for I/O-heavy workloads, not raw CPU performance.

### Quick Comparison

| Utility | Main Purpose |
|---|---|
| ExecutorService | Thread and task management |
| Future | Retrieve asynchronous results |
| CompletableFuture | Asynchronous chaining and composition |
| ConcurrentHashMap | Thread-safe key-value storage |
| CountDownLatch | Wait for multiple tasks to complete |
| Virtual Threads | Lightweight concurrency |

### Interview Conclusion

ExecutorService manages thread pools and task execution. Future provides asynchronous results, while CompletableFuture supports chaining and exception handling. ConcurrentHashMap enables safe concurrent map operations, and CountDownLatch coordinates multiple threads. Virtual threads, introduced in Java 21, make highly concurrent I/O-heavy applications easier to build, but they do not solve CPU bottlenecks or external resource limitations.

*Q8. Streams, lambdas and functional interfaces. How do lazy intermediate operations and terminal operations work, and what is the cost of boxing in streams? Explain map vs flatMap, Collectors.groupingBy, Optional (and its misuse), when parallel streams are harmful, and how variable capture works in lambdas (effectively final).*

## Streams, Lambdas and Functional Interfaces in Java

Java 8 introduced Streams, Lambda Expressions, and Functional Interfaces to support functional-style programming. They help write cleaner, more readable, and declarative code when working with collections and data.

### 1. What are Lambda Expressions?

A Lambda Expression is a concise way to implement a functional interface without creating a separate class.

Example:

```java
// Traditional approach
Runnable r = new Runnable() {
    public void run() {
        System.out.println("Hello Java");
    }
};

// Using Lambda
Runnable r = () -> System.out.println("Hello Java");
```

**Advantages:**
- Reduces boilerplate code.
- Improves readability.
- Supports functional programming.
- Works with Streams and functional interfaces.

### 2. What are Functional Interfaces?

A Functional Interface is an interface that contains exactly one abstract method. It can have multiple default and static methods.

It is also called a SAM (Single Abstract Method) interface.

Common examples:

| Interface | Method | Purpose |
|---|---|---|
| Predicate<T> | test() | Returns boolean |
| Function<T,R> | apply() | Converts one value into another |
| Consumer<T> | accept() | Consumes a value |
| Supplier<T> | get() | Supplies a value |
| Runnable | run() | Executes a task |

Example:

```java
Predicate<Integer> isEven = n -> n % 2 == 0;

System.out.println(isEven.test(10)); // true
```

### 3. How Java Streams Work

Streams provide a way to process collections of data using a sequence of operations.

A Stream does not store data itself; it processes data from a source such as a List, Set, or Array.

Streams have three main stages:

1. **Source:** Collection or data source.
2. **Intermediate Operations:** Transform or filter data.
3. **Terminal Operation:** Produces the final result or performs an action.

Example:

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);

List<Integer> result = numbers.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * 2)
    .collect(Collectors.toList());

System.out.println(result);
// [4, 8, 12]
```

### 4. Lazy Intermediate Operations vs Terminal Operations

**Intermediate Operations:**
- Return another Stream.
- Are lazy, meaning they do not execute immediately.
- Execute only when a terminal operation is called.

Examples: `filter()`, `map()`, `sorted()`, `distinct()`.

**Terminal Operations:**
- Trigger the actual stream processing.
- Produce a result or side effect.
- Consume the stream, so it cannot be reused.

Examples: `collect()`, `forEach()`, `count()`, `reduce()`, `findFirst()`.

Example:

```java
Stream<Integer> stream = numbers.stream()
    .filter(n -> n > 3)
    .map(n -> n * 2);

// Nothing is processed yet.

long count = stream.count();

// Processing starts here.
```

**Interview Point:** Streams use lazy evaluation to avoid unnecessary processing and allow optimizations such as short-circuiting.

### 5. What is Boxing in Streams?

Boxing means converting a primitive value into its corresponding wrapper object.

For example:
- int → Integer
- double → Double
- long → Long

When using `Stream<Integer>`, primitive integers are represented as Integer objects, which can introduce object allocation and memory overhead.

Java provides specialized primitive streams to avoid unnecessary boxing.

| Stream Type | Purpose |
|---|---|
| Stream<Integer> | Object-based integer processing |
| IntStream | Primitive int processing |
| LongStream | Primitive long processing |
| DoubleStream | Primitive double processing |

Example:

```java
// Boxing overhead
int sum1 = numbers.stream()
    .reduce(0, Integer::sum);

// Primitive stream
int sum2 = numbers.stream()
    .mapToInt(Integer::intValue)
    .sum();
```

**Interview Tip:** Prefer IntStream, LongStream, and DoubleStream for performance-sensitive primitive calculations.

### 6. map() vs flatMap()

Both are intermediate stream operations, but they serve different purposes.

**map():**
- Transforms each element into another element.
- Maintains one output element per input element.

Example:

```java
List<String> names = List.of("java", "python");

List<Integer> lengths = names.stream()
    .map(String::length)
    .collect(Collectors.toList());

// [4, 6]
```

**flatMap():**
- Transforms each element into a Stream and then flattens those streams into one stream.
- Useful when working with nested collections.

Example:

```java
List<List<Integer>> numbers = List.of(
    List.of(1, 2),
    List.of(3, 4)
);

List<Integer> result = numbers.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList());

// [1, 2, 3, 4]
```

**Comparison:**

| map() | flatMap() |
|---|---|
| One-to-one transformation | One-to-many transformation |
| Does not flatten nested streams | Flattens nested streams |
| Returns Stream<R> | Returns Stream<R> after flattening |

### 7. What is Collectors.groupingBy()?

`groupingBy()` is a collector used to group elements based on a particular property.

Example: Group employees by department.

```java
Map<String, List<Employee>> grouped =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment
        ));
```

It creates a Map where:
- Key = Department.
- Value = List of employees belonging to that department.

We can also perform counting:

```java
Map<String, Long> countByDepartment =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.counting()
        ));
```

Other useful collectors include:
- `toList()` – Collect elements into a List.
- `toSet()` – Collect elements into a Set.
- `joining()` – Join Strings.
- `counting()` – Count elements.
- `partitioningBy()` – Divide elements into true and false groups.

### 8. What is Optional?

Optional was introduced in Java 8 to represent a value that may or may not be present.

It helps reduce NullPointerException when handling potentially missing values.

Example:

```java
Optional<String> name =
    Optional.ofNullable(getUserName());

String result = name.orElse("Unknown");
```

Important methods:

| Method | Purpose |
|---|---|
| of() | Creates Optional with a non-null value |
| ofNullable() | Allows null values |
| empty() | Creates an empty Optional |
| isPresent() | Checks whether a value exists |
| ifPresent() | Executes an action if present |
| orElse() | Returns a default value |
| orElseGet() | Lazily supplies a default value |
| orElseThrow() | Throws an exception if empty |
| map() | Transforms the contained value |
| flatMap() | Transforms into another Optional and flattens it |

**Misuse of Optional:**

1. Using Optional as a field in every entity or DTO.
2. Calling `get()` without checking whether a value exists.
3. Using Optional just to avoid writing proper null handling.
4. Using `orElse()` when an expensive fallback should be evaluated lazily.

Important difference:

```java
optional.orElse(getDefaultValue());
```

The default method is evaluated even when the Optional contains a value.

```java
optional.orElseGet(() -> getDefaultValue());
```

The default method executes only when the Optional is empty.

**Interview Tip:** Optional is primarily intended for representing potentially absent return values, not as a universal replacement for null.

### 9. When Are Parallel Streams Harmful?

Parallel Streams allow stream operations to execute across multiple threads using the ForkJoinPool common pool by default.

Example:

```java
numbers.parallelStream()
    .filter(n -> n > 10)
    .forEach(System.out::println);
```

**Advantages:**
- Can improve performance for large datasets.
- Executes independent operations concurrently.
- Can utilize multiple CPU cores.

**Disadvantages:**
- Thread management introduces overhead.
- Small datasets may become slower.
- Shared mutable state can cause race conditions.
- Ordering may not be guaranteed with operations such as `forEach()`.
- Can compete with other tasks using the common ForkJoinPool.
- Blocking I/O operations can reduce performance.

**When to use:**
- Large datasets.
- CPU-intensive operations.
- Independent processing tasks.
- Operations that can be safely executed in parallel.

**When to avoid:**
- Small collections.
- Tasks involving shared mutable state.
- Blocking database or network operations.
- Operations requiring strict execution order.

### 10. How Does Variable Capture Work in Lambdas?

Java Lambdas can access local variables from their enclosing method, but those variables must be final or effectively final.

Effectively final means the variable is assigned once and its value is not changed afterward.

Example:

```java
int multiplier = 2;

List<Integer> result = numbers.stream()
    .map(n -> n * multiplier)
    .collect(Collectors.toList());
```

This works because `multiplier` is not modified after initialization.

However:

```java
int multiplier = 2;

multiplier = 3;

numbers.forEach(n -> System.out.println(n * multiplier));
```

This is invalid because the local variable is modified and is no longer effectively final.

**Why does Java enforce this?**

- Prevents unexpected changes to captured local variables.
- Makes lambda behavior easier to reason about.
- Avoids concurrency-related problems involving captured local variables.

**Important:** A lambda can still modify the internal state of an object referenced by a captured variable, but doing so in concurrent operations can introduce race conditions.

### Interview Conclusion

Streams provide declarative data processing through lazy intermediate operations and terminal operations. Lambdas simplify functional programming, while functional interfaces define single abstract methods. `map()` transforms elements, whereas `flatMap()` flattens nested structures. Collectors simplify grouping and aggregation, Optional helps represent missing values, and parallel streams can improve CPU-bound workloads when used carefully. Java also enforces effectively final local variables to make lambda variable capture predictable.

*Q9. OOP, generics and modern Java features. What are the differences between abstract classes and interfaces (default and static methods), and how do you apply SOLID in practice? Explain generics type erasure, wildcards (? extends vs ? super, PECS), and records, sealed classes, pattern matching and switch expressions from Java 14 to 21.*

## OOP, Generics and Modern Java Features

### 1. Abstract Classes vs Interfaces

Both abstract classes and interfaces provide abstraction in Java, but they serve different purposes.

**Abstract Class:**
- Declared using the `abstract` keyword.
- Can contain abstract and concrete methods.
- Can have constructors and instance variables.
- Supports single class inheritance.
- Useful when multiple related classes share common state and behavior.

**Interface:**
- Defines a contract that implementing classes must follow.
- Supports multiple interface implementation.
- Can contain abstract, default, static, and private methods.
- Cannot have constructors or ordinary instance variables.
- Interface fields are implicitly `public static final`.

**Default and Static Methods:**

- **Default Method:** Provides a method implementation inside an interface. Implementing classes can use or override it.
- **Static Method:** Belongs to the interface itself and is called using the interface name.

Example:

```java
interface Payment {
    void pay();

    default void printStatus() {
        System.out.println("Payment processing");
    }

    static void info() {
        System.out.println("Payment Interface");
    }
}

class UpiPayment implements Payment {
    public void pay() {
        System.out.println("UPI Payment");
    }
}
```

**Comparison:**

| Feature | Abstract Class | Interface |
|---|---|---|
| Methods | Abstract and concrete | Abstract, default, static, private |
| Variables | Instance variables allowed | Public static final constants |
| Constructor | Yes | No |
| Multiple inheritance | No | Yes, multiple interfaces |
| Access modifiers | Flexible | Depends on method type |
| Main purpose | Shared implementation | Common contract |

**When to use:**
- Use abstract classes when related classes share state and common implementation.
- Use interfaces when different classes need to follow the same contract.

### 2. SOLID Principles

SOLID is a set of five object-oriented design principles that help create maintainable, flexible, and loosely coupled applications.

**1. Single Responsibility Principle (SRP)**

A class should have only one responsibility or one reason to change.

Example: Instead of handling user data, email sending, and database operations in one class, separate them into UserService, EmailService, and UserRepository.

**2. Open/Closed Principle (OCP)**

Software entities should be open for extension but closed for modification.

Example: Instead of modifying an existing payment service for every payment type, create a Payment interface and implement UpiPayment, CardPayment, and CashPayment.

**3. Liskov Substitution Principle (LSP)**

A child class should be replaceable with its parent class without breaking application behavior.

Example: If a class implements a Bird abstraction, it should not violate the expected behavior of that abstraction. A penguin should not inherit a flying behavior it cannot support.

**4. Interface Segregation Principle (ISP)**

Clients should not be forced to implement methods they do not need.

Example: Instead of one large Worker interface containing work(), eat(), and sleep(), create smaller interfaces based on specific responsibilities.

**5. Dependency Inversion Principle (DIP)**

High-level modules should depend on abstractions rather than concrete implementations.

Example:

```java
interface NotificationService {
    void send(String message);
}

class EmailNotification implements NotificationService {
    public void send(String message) {
        System.out.println("Email sent");
    }
}

class UserService {
    private final NotificationService notification;

    UserService(NotificationService notification) {
        this.notification = notification;
    }
}
```

Here, UserService depends on an interface rather than directly depending on EmailNotification.

### 3. What Are Generics?

Generics allow us to write reusable and type-safe code by specifying the type of objects a class, interface, or method can work with.

Example:

```java
List<String> names = new ArrayList<>();

names.add("Java");
names.add("Python");

// names.add(100); // Compilation error
```

Without generics, we would need explicit type casting, and incorrect types could cause runtime ClassCastException.

### 4. What Is Type Erasure?

Java implements generics using a mechanism called Type Erasure.

It means generic type information is mostly removed during compilation to maintain compatibility with older Java versions.

Example:

```java
List<String> names = new ArrayList<>();
List<Integer> numbers = new ArrayList<>();
```

At runtime, both are essentially represented as List.

**Important points:**
- Generic type parameters are erased at runtime.
- Unbounded type parameters are replaced with Object.
- Bounded type parameters are replaced with their upper bound.
- You cannot directly create `new T()` or `new T[]`.
- You cannot use primitive types directly as generic arguments; use wrapper classes.

### 5. Wildcards: ? extends vs ? super

Wildcards allow flexible generic type handling.

**1. ? extends T**

Means the wildcard accepts T or any subclass of T.

It is mainly used when reading data from a generic collection.

Example:

```java
List<? extends Number> numbers =
    List.of(10, 20, 30);

Number value = numbers.get(0);
```

You can safely read elements as Number, but generally cannot add elements because the exact subtype is unknown.

**2. ? super T**

Means the wildcard accepts T or any superclass of T.

It is mainly used when adding or consuming values.

Example:

```java
List<? super Integer> numbers =
    new ArrayList<Number>();

numbers.add(10);
numbers.add(20);
```

You can safely add Integer values, but reading elements gives you Object.

**PECS Principle:**

PECS stands for Producer Extends, Consumer Super.

- If a collection produces data for you to read, use `? extends T`.
- If a collection consumes data that you want to add, use `? super T`.

Example:

```java
public static <T> void copy(
    List<? extends T> source,
    List<? super T> destination
) {
    for (T item : source) {
        destination.add(item);
    }
}
```

### 6. Records (Java 16)

Records are special classes introduced as a standard feature in Java 16 to represent immutable data carriers with less boilerplate code.

They automatically provide:
- Constructor.
- Accessor methods.
- equals().
- hashCode().
- toString().

Example:

```java
public record Employee(
    int id,
    String name,
    double salary
) {}
```

Usage:

```java
Employee emp = new Employee(1, "Dev", 40000);

System.out.println(emp.name());
System.out.println(emp.salary());
```

**Important:** Records are shallowly immutable. Their component fields are final, but referenced mutable objects can still be modified.

### 7. Sealed Classes (Java 17)

Sealed classes restrict which classes can extend or implement them.

They provide better control over inheritance and are useful when we want a fixed set of permitted subclasses.

Example:

```java
sealed class Payment
    permits UpiPayment, CardPayment {
}

final class UpiPayment extends Payment {
}

final class CardPayment extends Payment {
}
```

Permitted subclasses must declare themselves as:
- `final` – Cannot be extended further.
- `sealed` – Can restrict their own subclasses.
- `non-sealed` – Allows unrestricted inheritance.

**Use case:** Payment types, notification types, and controlled domain models.

### 8. Pattern Matching (Java 16–21)

Pattern matching simplifies type checking and casting.

Traditionally:

```java
if (obj instanceof String) {
    String value = (String) obj;
    System.out.println(value.length());
}
```

Using pattern matching:

```java
if (obj instanceof String value) {
    System.out.println(value.length());
}
```

Java automatically checks the type and creates the variable.

**Pattern Matching for switch (Java 21):**

It allows switch statements to match different object types.

```java
static String process(Object obj) {
    return switch (obj) {
        case Integer i -> "Integer: " + i;
        case String s -> "String: " + s;
        case Double d -> "Double: " + d;
        default -> "Unknown";
    };
}
```

### 9. Switch Expressions (Java 14)

Switch expressions were introduced as a standard feature in Java 14.

Unlike traditional switch statements, switch expressions return a value directly.

**Traditional Switch:**

```java
String result;

switch (day) {
    case 1:
        result = "Monday";
        break;
    case 2:
        result = "Tuesday";
        break;
    default:
        result = "Invalid";
}
```

**Switch Expression:**

```java
String result = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    default -> "Invalid";
};
```

Advantages:
- Less boilerplate code.
- No accidental fall-through with arrow cases.
- Can directly return values.
- Supports exhaustive handling of cases.

### 10. Java Modern Features: Version Summary

| Feature | Standard Java Version |
|---|---|
| Lambda Expressions | Java 8 |
| Default Interface Methods | Java 8 |
| Records | Java 16 |
| Pattern Matching for instanceof | Java 16 |
| Switch Expressions | Java 14 |
| Sealed Classes | Java 17 |
| Pattern Matching for switch | Java 21 |
| Record Patterns | Java 21 |

### Interview Conclusion

Abstract classes provide shared state and implementation, while interfaces define contracts. SOLID principles improve maintainability and reduce coupling. Generics provide compile-time type safety, while type erasure removes most generic type information at runtime. PECS helps choose between `extends` and `super`. Modern Java features such as Records, Sealed Classes, Pattern Matching, and Switch Expressions reduce boilerplate and make code more expressive and maintainable.

*Q10. Class loading, reflection and the JIT. How do the class loader hierarchy (bootstrap, platform, application) and the delegation model work, and what is a ClassNotFoundException vs NoClassDefFoundError? How do reflection and dynamic proxies power frameworks like Spring, and how does the JIT (C1/C2, inlining, warm-up) affect benchmarking?*

## Class Loading, Reflection and JIT Compiler in Java

### 1. What is Class Loading?

Class Loading is the process by which the JVM loads `.class` files into memory when they are required during application execution.

Java uses ClassLoaders to load classes dynamically.

The class-loading process generally involves three phases:

1. **Loading:** Loads the bytecode and creates a Class object.
2. **Linking:** Verifies bytecode, prepares static fields, and resolves symbolic references.
3. **Initialization:** Executes static initializers and assigns explicit static variable values.

### 2. ClassLoader Hierarchy

Java provides three main built-in ClassLoaders.

**1. Bootstrap ClassLoader**
- Loads core Java classes.
- Loads classes from fundamental Java modules such as `java.lang` and `java.util`.
- Implemented natively by the JVM.

**2. Platform ClassLoader**
- Loads platform classes provided by the JDK.
- Replaced the Extension ClassLoader in Java 9.

**3. Application ClassLoader**
- Also called the System ClassLoader.
- Loads application classes from the classpath or module path.

Hierarchy:

```text
Bootstrap ClassLoader
        |
Platform ClassLoader
        |
Application ClassLoader
        |
Custom ClassLoaders
```

### 3. What is the Delegation Model?

Java uses the Parent Delegation Model for class loading.

When a ClassLoader receives a request to load a class:

1. It first checks whether the class is already loaded.
2. It delegates the request to its parent ClassLoader.
3. The parent tries to load the class.
4. If the parent cannot find it, the child attempts to load it itself.

**Why is this useful?**

- Prevents duplicate loading of core Java classes.
- Improves security.
- Ensures standard Java classes are loaded by trusted ClassLoaders.

Custom ClassLoaders can override the default behavior when specialized loading is required.

### 4. ClassNotFoundException vs NoClassDefFoundError

Both occur when the JVM cannot find or load a required class, but their situations are different.

**ClassNotFoundException:**
- A checked exception.
- Occurs when an application explicitly tries to load a class by name but the class cannot be found.
- Commonly occurs with `Class.forName()` or `ClassLoader.loadClass()`.

Example:

```java
Class.forName("com.example.User");
```

If the class is unavailable, ClassNotFoundException can occur.

**NoClassDefFoundError:**
- An unchecked Error.
- Occurs when the JVM needs a class during execution but cannot find its definition.
- Can happen when a class was available during compilation but is missing at runtime.
- Can also occur when class initialization previously failed.

**Comparison:**

| Feature | ClassNotFoundException | NoClassDefFoundError |
|---|---|---|
| Type | Checked Exception | Error |
| Occurs during | Explicit class loading | Runtime class resolution/loading |
| Common cause | Missing dynamically loaded class | Missing runtime dependency |
| Example | Class.forName() | Missing JAR at runtime |

### 5. What is Reflection in Java?

Reflection allows Java applications to inspect and interact with classes, methods, constructors, and fields at runtime.

It is provided through the `java.lang.reflect` package.

Using reflection, we can:
- Inspect class information.
- Access methods and fields.
- Invoke methods dynamically.
- Create objects at runtime.
- Inspect annotations.

Example:

```java
class User {
    public void display() {
        System.out.println("Hello User");
    }
}

public class Main {
    public static void main(String[] args)
            throws Exception {

        Class<?> clazz = User.class;

        Object obj = clazz.getDeclaredConstructor()
                          .newInstance();

        Method method = clazz.getMethod("display");

        method.invoke(obj);
    }
}
```

Output:

```text
Hello User
```

**Advantages:**
- Supports dynamic behavior.
- Helps frameworks inspect application classes.
- Enables annotation processing and dependency injection.

**Disadvantages:**
- Can be slower than direct method calls.
- Reduces compile-time type safety.
- Can make debugging difficult.
- Access to private members may be restricted by Java module boundaries.

### 6. How Does Spring Use Reflection?

Spring uses reflection extensively to implement features such as Dependency Injection and annotation-based configuration.

For example:

```java
@Component
class UserService {

    @Autowired
    private UserRepository repository;
}
```

At runtime, Spring:
1. Scans application classes.
2. Identifies annotations such as `@Component` and `@Service`.
3. Creates objects (beans).
4. Inspects dependencies.
5. Injects required dependencies using reflection or other mechanisms.

This allows developers to avoid manually creating and connecting every object.

**Interview Point:** Spring uses reflection, bean metadata, and other runtime mechanisms to manage objects and dependencies automatically.

### 7. What Are Dynamic Proxies?

Dynamic Proxies allow Java to create objects that implement interfaces at runtime and intercept method calls.

Java provides `java.lang.reflect.Proxy` and `InvocationHandler` for this functionality.

Example:

```java
interface Payment {
    void pay();
}

class PaymentHandler implements InvocationHandler {

    public Object invoke(
        Object proxy,
        Method method,
        Object[] args
    ) {
        System.out.println("Before method execution");

        return null;
    }
}
```

A proxy object can intercept calls and execute additional logic before or after the actual method.

**How Does Spring Use Proxies?**

Spring uses proxies for several features:

- `@Transactional` – Manages transaction boundaries.
- `@Cacheable` – Adds caching behavior.
- `@Async` – Executes methods asynchronously.
- Method-level security – Applies authorization checks.

Spring commonly uses:
- JDK Dynamic Proxies for interface-based proxying.
- CGLIB-based proxies for subclass-based proxying.

**Important:** Proxy-based Spring AOP generally intercepts external calls through the proxy. Self-invocation within the same object normally bypasses proxy-based advice.

### 8. What Is JIT Compiler?

JIT stands for Just-In-Time Compiler.

The JVM initially executes Java bytecode using the interpreter. During execution, it identifies frequently executed methods and compiles them into optimized native machine code.

This improves application performance over time.

**How does JIT work?**

1. Java source code is compiled into bytecode by `javac`.
2. JVM starts executing bytecode.
3. The JVM monitors frequently executed methods.
4. Hot methods are compiled into native machine code.
5. Runtime optimizations improve execution performance.

### 9. C1 vs C2 Compiler

Modern HotSpot JVMs commonly use two JIT compilation tiers.

**C1 Compiler (Client Compiler):**
- Focuses on faster compilation.
- Produces optimized code relatively quickly.
- Useful for applications that need performance improvements early.

**C2 Compiler (Server Compiler):**
- Focuses on more aggressive optimization.
- Takes longer to compile.
- Produces highly optimized machine code.
- Useful for frequently executed, performance-critical methods.

| Feature | C1 | C2 |
|---|---|---|
| Compilation speed | Faster | Slower |
| Optimization | Moderate | Aggressive |
| Main focus | Quick execution improvement | Maximum performance |
| Compilation overhead | Lower | Higher |

Tiered compilation allows the JVM to use both compilers as an application runs.

### 10. What Is Method Inlining?

Inlining is a JIT optimization where the compiler replaces a method call with the actual method body.

Example:

```java
public int add(int a, int b) {
    return a + b;
}

public int calculate() {
    return add(10, 20);
}
```

The JIT may inline the `add()` method directly into `calculate()`.

**Advantages:**
- Reduces method call overhead.
- Enables further optimizations.
- Improves execution performance.

Inlining depends on factors such as method size, call frequency, and runtime profiling.

### 11. What Is JVM Warm-Up?

JVM Warm-Up is the period during which the JVM collects runtime information and optimizes frequently executed code through JIT compilation.

During initial execution:
- Methods may run through interpretation.
- JIT compilation gradually occurs.
- Runtime optimizations improve performance.

After warm-up, the application may execute significantly faster.

**Why is this important for benchmarking?**

If we benchmark Java code immediately after startup, results may be misleading because the JIT has not completed its optimizations.

**Best Practices for Java Benchmarking:**
1. Perform warm-up iterations before measurement.
2. Use JMH (Java Microbenchmark Harness).
3. Avoid dead-code elimination by consuming benchmark results.
4. Avoid constant-folding and unrealistic test data.
5. Run multiple measurement iterations.
6. Consider garbage collection and JVM configuration.

Example JMH annotations:

```java
@Benchmark
public int calculate() {
    return 10 + 20;
}
```

JMH is specifically designed to produce reliable JVM microbenchmark results.

### Interview Conclusion

Java uses a hierarchical ClassLoader system with parent delegation to load classes securely. Reflection allows runtime inspection and manipulation of classes, while dynamic proxies enable frameworks such as Spring to implement transactions, caching, and dependency injection. The JIT compiler improves performance by compiling frequently executed bytecode into optimized native code using C1 and C2. Because of JIT compilation and runtime optimizations, proper warm-up is essential for reliable Java benchmarking.