---
title: "ArraySet: Simple Ordered Unique Collection"
description: "A set implementation based on a dynamic array, maintaining unique elements."
keywords: "arrayset, set, array, unique, c++, data structures"
category: "Data Structures"
---

# ArraySet: Array-Based Set

`ArraySet` is a template class that stores unique elements in a dynamic array, and works by sorting.

## Usage Example

```cpp
#include "ds/ArraySet.h"
#include <iostream>

void setExample() {
    ArraySet<int> numbers;

    // Adding elements
    numbers.add(10);
    numbers.add(20);
    numbers.add(10); // Duplicate ignored, returns true

    // Containment check
    if (numbers.contains(10)) {
        std::cout << "10 is present" << std::endl;
    }

    // Removal
    numbers.remove(20);

    // Iteration
    for (int item : numbers) {
        std::cout << item << " ";
    }
}
```

## API Reference

### Constructors

- `ArraySet<T>(int start_capacity = 0)`
    - Constructs an empty array set with optional initial capacity.
- `ArraySet<T>(const T *src, int size)`
    - Constructs a set and populates it from a raw array.

### Modification

- `bool add(T item)`
    - Adds an element. Returns `true` if already present, `false` otherwise.
- `void addFrom(const ArrayList<T> &list)` / `void addFrom(const ArraySet<T> &other)`
    - Adds elements from another collection.
- `T pop()`
    - Removes and returns the last element.
- `bool remove(T key)`
    - Removes the specified element. Returns `true` if found and removed.
- `void clear()`
    - Removes all elements from the set.

### Access and Information

- `bool contains(T query) const`
    - Returns `true` if the element is present.
- `int size() const`
    - Returns the number of elements.
- `T& get(int i) const`
    - Returns the element at index `i`.
- `T maximum()` / `T minimum()`
    - Returns the largest or smallest element in the set.

---

## Performance Considerations

While `ArraySet` is very memory-efficient, many of its operations are O(N) because it relies on linear searches to
ensure uniqueness and find elements for removal. For large datasets where performance is critical, [[HashSet]] is
generally more appropriate.

`ArraySet` is best used when a sorted collection is required, especially for querying minimum and maximum elements,
or for iterating over elements in sorted order.
