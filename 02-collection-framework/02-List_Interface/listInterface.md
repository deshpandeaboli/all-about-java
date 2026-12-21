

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

# Understanding List<String> names = new ArrayList<>();

Before learning the methods of the List interface, let's understand what this statement actually means.

```java
List<String> names = new ArrayList<>();
```

This single statement involves interfaces, classes, generics, reference variables, objects, constructors and the diamond operator.

## 1. List

```java
List<String>
```

- `List` is an interface in the Java Collection Framework.
- It represents an ordered collection of elements.
- It maintains the sequence of elements.
- It allows duplicate elements.
- It provides index-based access.
- Implementations such as `ArrayList` allow null values.

**Why is List an interface?**

An interface acts as a blueprint or contract. It defines which operations are available but does not provide the complete implementation of those operations.

For example, the List interface defines operations such as:
- `add()`
- `get()`
- `remove()`
- `set()`

The implementing classes provide the actual working implementation.

Since List is an interface, we cannot directly create its object.

```java
List<String> names = new List<>(); // Invalid
```

## 2. String – Generic Type

```java
List<String>
```

`<String>` represents the generic type parameter.

Generics allow us to specify what type of elements a collection can store.

For example:

```java
List<String> names = new ArrayList<>();
List<Integer> numbers = new ArrayList<>();
List<Double> prices = new ArrayList<>();
```

Here:

- `String` means the List stores String elements.
- `Integer` means the List stores Integer elements.
- `Double` means the List stores Double elements.

### What is E in List<E>?

The original declaration of the List interface is:

```java
public interface List<E> extends Collection<E>
```

Here, `E` is a type parameter. It acts as a placeholder for the element type.

When we write:

```java
List<String>
```

The type parameter `E` is specified as `String`.

### Why do we use Generics?

Generics provide **type safety at compile time**.

For example:

```java
List<String> names = new ArrayList<>();

names.add("Pam");
names.add("Anna");

names.add(100); // Compile-time error
```

Since the List is declared to store String elements, Java prevents us from adding an Integer.

## 3. Angle Brackets < >

The symbols `< >` are called angle brackets.

They are used to specify generic type parameters.

```java
List<String>
```

Here, `String` is the generic type argument.

## 4. names – Reference Variable

```java
List<String> names
```

- `names` is a reference variable.
- It refers to the ArrayList object created in memory.
- It allows us to access the object's methods.

The reference variable is declared using the List interface as its reference type.

## 5. new – Object Creation

```java
new ArrayList<>()
```

The `new` keyword is used to create an object.

In this statement:

- Memory is allocated for the new object.
- The constructor is invoked to initialise it.
- A reference to the created object is returned.

The object is created in heap memory.

**Important:** `new` is one way to create objects in Java. Objects can also be obtained through other mechanisms, such as factory methods.

## 6. ArrayList – Class

```java
new ArrayList<>()
```

- `ArrayList` is a concrete class.
- It implements the List interface.
- It provides the actual implementation of the operations defined by List.

Remember:

- `List` defines **what operations are available**.
- `ArrayList` provides **how those operations are implemented**.

## 7. Diamond Operator <>

```java
new ArrayList<>()
```

The empty angle brackets `<>` are called the **diamond operator**.

It allows Java to infer the generic type from the context.

For example:

```java
List<String> names = new ArrayList<>();
```

Java understands that the ArrayList should also use the String type.

It is equivalent to writing:

```java
List<String> names = new ArrayList<String>();
```

Therefore, we don't need to repeat the generic type on both sides.

## 8. Parentheses ( )

```java
new ArrayList<>()
```

The parentheses indicate a constructor invocation.

A constructor is a special member of a class used to initialise an object when it is created.

Here, the no-argument constructor of ArrayList is called.

At a high level, it initialises an empty ArrayList.

No elements have been added yet.

We will understand the internal working of ArrayList separately.

---

## Complete Breakdown

```java
List<String> names = new ArrayList<>();
```

| Part | Meaning |
|---|---|
| `List` | Interface and reference type |
| `<String>` | Generic type argument |
| `names` | Reference variable |
| `=` | Assignment operator |
| `new` | Creates an object |
| `ArrayList` | Concrete class implementing List |
| `<>` | Diamond operator |
| `()` | Constructor invocation |

### Final Understanding

```text
List<String> names = new ArrayList<>();
     |       |             |
     |       |             └── Creates an ArrayList object
     |       |
     |       └── Reference variable
     |
     └── List interface with String as its element type
```

**Remember:**

We use the List interface as the reference type and ArrayList as the implementation class.

This gives us flexibility to change the implementation without changing the rest of the code, as long as the replacement class implements List and supports the operations we use.


