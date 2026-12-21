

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
