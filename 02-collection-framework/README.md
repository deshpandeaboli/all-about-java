# Java Collection Framework (JCF)

## 1. Introduction

The **Java Collection Framework (JCF)** is a set of classes and interfaces that provide ready-made data structures to store, manage, and manipulate groups of objects efficiently.

Java provides different interfaces such as `List`, `Set`, and `Queue`, along with the `Map` interface. These interfaces have ready-made implementation classes such as `ArrayList`, `HashSet`, `HashMap`, and `PriorityQueue`.

Instead of implementing common data structures from scratch, developers can use these built-in classes.

### Example

```java
List<String> names = new ArrayList<>();

names.add("Anna");
names.add("Rachel");
names.add("Pam");
```

Here:
- `List` is an interface.
- `ArrayList` is an implementation class.
- `names` is a reference variable that stores multiple elements.

## 2. Features of Java Collection Framework

### 1. Ready-to-use Data Structures
Java provides predefined classes such as `ArrayList`, `HashSet`, and `HashMap` to store and manage data without implementing data structures manually.

### 2. Standard Interfaces
JCF provides interfaces such as `Collection`, `List`, `Set`, `Queue`, and `Map`.

These interfaces define standard methods and behaviours that their implementation classes follow.

### 3. Dynamic Resizing
Unlike arrays, which have a fixed size once created, many collection implementations can dynamically grow or shrink as elements are added or removed.

**Example:**
```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
```

We do not need to specify the size of an ArrayList beforehand.

### 4. Built-in Utility Methods
Java provides the `Collections` utility class, which offers methods to perform common operations on collections.

Examples:
- `sort()` – Sorts elements.
- `reverse()` – Reverses the order of elements.
- `shuffle()` – Randomly rearranges elements.
- `binarySearch()` – Searches for an element in a sorted list.

### 5. Code Reusability
Developers can reuse existing collection classes instead of writing their own implementations for common data structures.

### 6. Improved Productivity and Maintainability
JCF reduces boilerplate code and provides standard ways to work with data, making applications easier to develop, maintain, and modify.

## 3. Important Points to Remember

- JCF consists of interfaces, implementation classes, and utility algorithms.
- `List`, `Set`, and `Queue` are part of the Collection hierarchy.
- `Map` is part of the Collection Framework but does not extend the `Collection` interface.
- Collections store objects, not primitive data types directly. Wrapper classes such as `Integer` and `Double` are used for primitive values.
- The `Collections` class provides utility methods to operate on collections.

---
## Java Collection Framework Hierarchy

```mermaid
flowchart TD
    A["Java Collection Framework"]

    A --> B["Collection Interface"]
    A --> M["Map Interface"]

    B --> C["List"]
    B --> D["Set"]
    B --> E["Queue"]

    C --> F["ArrayList"]
    C --> G["LinkedList"]
    C --> H["Vector"]
    H --> I["Stack"]

    D --> J["HashSet"]
    D --> K["LinkedHashSet"]
    D --> L["TreeSet"]

    E --> N["PriorityQueue"]
    E --> O["Deque"]
    O --> P["ArrayDeque"]
    O --> G

    M --> Q["HashMap"]
    M --> R["LinkedHashMap"]
    M --> S["TreeMap"]
    M --> T["Hashtable"]
```

