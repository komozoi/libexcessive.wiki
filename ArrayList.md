---
title: "ArrayList: Dynamic Array Implementation"
description: "A fast, contiguous-memory dynamic array with efficient random access."
keywords: "arraylist, dynamic array, performance, c++"
category: "Data Structures"
---

# ArrayList: Dynamic Array

`ArrayList` is a dynamic array implementation that stores elements in contiguous memory. It provides
O(1) random access and amortized O(1) insertion at the end.  It is very much similar to its Java counterpart.

## Characteristics

- **Contiguous Memory**: Elements are stored in a single block of memory, ensuring excellent cache locality.
- **Random Access**: Accessing any element by index is an O(1) operation.
- **Dynamic Resizing**: Automatically expands its capacity when more space is needed.

## Usage Example

```cpp
#include "ds/ArrayList.h"
#include <iostream>

void listExample() {
    ArrayList<int> list;

    // Adding elements
    list.add(10);
    list.add(20);
    list.add(30);

    // Efficient random access
    std::cout << "Element at index 1: " << list.get(1) << std::endl;

    // Iteration
    for (int value : list) {
        std::cout << value << " ";
    }
}
```

## API Reference

### Constructors

- `ArrayList<T>(int start_capacity = 0)`
    - Constructs an empty list with an optional initial capacity.
- `ArrayList<T>(const T* src, int size)`
    - Constructs a list and populates it from a raw array.
- `ArrayList<T>(std::initializer_list<T> initList)`
    - Supports brace-initialization (e.g., `{1, 2, 3}`).

### Modification

- `T& add(const T& item)` / `T& add(T& &item)`
    - Appends an item to the end of the list.
- `T& addFirst(const T& item)`
    - Prepends an item to the beginning of the list (O(N)).
- `void addMany(const ArrayList<T>& list)` / `void addMany(const T* values, int count)`
    - Appends multiple elements to the end.
- `T pop()`
    - Removes and returns the last element.
- `void unorderedRemove(int i)`
    - Removes the element at index `i` by swapping it with the last element (O(1)).
- `void clear()`
    - Removes all elements from the list.

### Access and Information

- `int size() const`
    - Returns the number of elements in the list.
- `T& get(int i) const`
    - Returns a reference to the element at index `i`.
- `T* getMemory() const`
    - Returns a pointer to the internal contiguous memory block.

### Memory Management

- `void resize(int newLength)`
    - Resizes the internal buffer to exactly `newLength`.
- `bool prepare(int size)`
    - Ensures the list has at least `size` capacity.
    - Returns `false` if allocation fails, otherwise `true`.
    - Allocation failure does not corrupt nor delete the existing elements.

---

## Performance Considerations

While `ArrayList` provides very fast access and appends, insertions or removals at the beginning or middle of the list
require shifting elements, making them O(N) operations. If frequent modifications at both ends are needed, consider
using [[LinkedList]].
