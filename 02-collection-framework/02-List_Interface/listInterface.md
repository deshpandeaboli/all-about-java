

## List Interface Hierarchy

```mermaid
classDiagram
    direction TB

    class Iterable {
        <<interface>>
    }

    class Collection {
        <<interface>>
    }

    class List {
        <<interface>>
    }

    class ArrayList {
        <<class>>
    }

    class LinkedList {
        <<class>>
    }

    class Vector {
        <<class>>
    }

    class Stack {
        <<class>>
    }

    Iterable <|-- Collection : extends
    Collection <|-- List : extends

    List <|.. ArrayList : implements
    List <|.. LinkedList : implements
    List <|.. Vector : implements

    Vector <|-- Stack : extends
```
## 2. List Interface in Java

### What is the List Interface?

The **List interface** is a child interface of the `Collection` interface in Java. It represents an ordered collection of elements.

The List interface has the following characteristics:

1. **Maintains Insertion Order:** Elements are stored in the order in which they are inserted.
2. **Allows Duplicates:** Multiple elements with the same value can be stored.
3. **Index-Based Access:** Elements can be accessed using their index, starting from `0`.
4. **Allows Null Values:** List implementations generally support multiple `null` values.

### Example

```java
List<String> names = new ArrayList<>();

names.add("Aboli");
names.add("Rahul");
names.add("Priya");
names.add("Aboli");
```

**Output / Stored Elements:**

| Index | Element |
|---|---|
| 0 | Anna |
| 1 | Rachel |
| 2 | Pam|
| 3 | Anna |

**Observations:**
- `"Anna"` appears twice, demonstrating that duplicates are allowed.
- The insertion order is maintained.
- `"Priya"` can be accessed using `names.get(2)`.

### Creating an Object of List

`List` is an interface, so we cannot create its object directly using `new List()`.

Instead, we create an object of a concrete class that implements the List interface.

```java
List<String> names = new ArrayList<>();
```

Here:

- `List<String>` – Reference type (interface).
- `names` – Reference variable.
- `new ArrayList<>()` – Creates an object of the ArrayList class.
- `ArrayList` – A concrete class that implements the List interface.

**Important:** We use the interface as the reference type and its implementing class to create the object. This provides flexibility to change the implementation without changing the reference type.

For example:

```java
List<String> names = new LinkedList<>();
```

Both `ArrayList` and `LinkedList` implement the `List` interface.

## 3. Characteristics of the List Interface

The List interface provides the following important characteristics:

### 1. Maintains Insertion Order

A List maintains the order in which elements are inserted.

For example:

```java
List<String> names = new ArrayList<>();

names.add("Pam");
names.add("Anna");
names.add("Rachel");
```

The elements are stored in the same order:

```text
[Pam, Anna, Rachel]
```

### 2. Allows Duplicate Elements

A List allows the same element to be stored multiple times.

```java
names.add("Pam");
names.add("Anna");
names.add("Pam");
```

Result:

```text
[Pam, Anna, Pam]
```

Here, `"Pam"` appears twice, which is allowed in a List.

### 3. Index-Based Access

A List provides index-based access to its elements.

- Indexing starts from `0`.
- The first element is at index `0`.
- The second element is at index `1`.

We can retrieve an element using the `get()` method.

```java
System.out.println(names.get(0));
```

Output:

```text
Pam
```

### 4. Allows Null Values

List implementations such as ArrayList and LinkedList allow multiple `null` values.

```java
List<String> names = new ArrayList<>();

names.add("Pam");
names.add(null);
names.add("Anna");
names.add(null);
```

Result:

```text
[Pam, null, Anna, null]
```

**Note:** Whether null values are supported depends on the particular List implementation.

## Negative Indexing in Java List

Java List does **not support negative indexing**.

Unlike Python, where `-1` can be used to access the last element, Java requires a valid non-negative index.

### Example

```java
List<String> names = new ArrayList<>();

names.add("Pam");
names.add("Anna");
names.add("Rachel");
names.add("John");
```

**List elements:**

| Index | Element |
|---|---|
| 0 | Pam |
| 1 | Anna |
| 2 | Rachel |
| 3 | John |

### Accessing an Element Using a Negative Index

```java
System.out.println(names.get(-1));
```

**Output:**

```text
Exception in thread "main"
java.lang.IndexOutOfBoundsException
```

**Reason:** `-1` is not a valid index in Java List. Valid indexes range from `0` to `size() - 1`.

### How to Access the Last Element?

Since an ArrayList is dynamically resizable, its size can change during program execution.

We can use the `size()` method to determine the total number of elements and calculate the last valid index.

**Formula:**

```java
lastIndex = list.size() - 1;
```

**Example:**

```java
System.out.println(names.get(names.size() - 1));
```

**Output:**

```text
John
```

### Accessing the Second-Last Element

```java
System.out.println(names.get(names.size() - 2));
```

**Output:**

```text
Rachel
```

### Handling an Empty List

If a List is empty, `size()` returns `0`. Therefore, `size() - 1` becomes `-1`, which is an invalid index.

Always check whether the List is empty before accessing its last element.

```java
if (!names.isEmpty()) {
    System.out.println(names.get(names.size() - 1));
}
```

### Important Points

- Java List does not support negative indexing.
- The first index is always `0`.
- The last valid index is `size() - 1`.
- `size()` returns the total number of elements, not the last index.
- `isEmpty()` checks whether the List contains any elements.
- Accessing an invalid index throws `IndexOutOfBoundsException`.
