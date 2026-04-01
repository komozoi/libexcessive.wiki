---
title: "HashSet: Fast Unique Storage"
description: "A high-performance hash set for storing unique keys efficiently using open addressing and linear probing."
keywords: "hashset, set, hash, unique, performance, c++, cache-friendly"
category: "Data Structures"
---

# HashSet: Fast Hash Set

`HashSet` is a template class that stores unique elements in a hash-based collection. It is optimized for performance
with a cache-efficient memory layout.

## Characteristics

- **Unique Elements**: Automatically prevents duplicate keys.
- **Cache-Efficient Layout**: Keys and presence tracking are stored in separate arrays allocated within a single memory
  block.
- **Fast Lookup**: Uses open addressing with linear probing for O(1) average-case lookups.
- **Dynamic Resizing**: Automatically expands and rehashes to maintain performance.

## Usage Example

```cpp
#include "ds/HashSet.h"
#include <iostream>

void setExample() {
    HashSet<int> numbers;

    // Adding elements
    numbers.add(10);
    numbers.add(20);
    numbers.add(10); // Not added, returns true

    // Fast containment check
    if (numbers.contains(10)) {
        std::cout << "10 is in the set" << std::endl;
    }

    // Removing an element
    numbers.remove(20);

    // Iteration
    for (int key : numbers) {
        std::cout << key << " ";
    }
}
```

## API Reference

### Constructors

- `HashSet<K>(unsigned int capacity = 16)`
    - Constructs an empty hash set with the given initial capacity.
- `HashSet<K>(const K *src, unsigned int qty)`
    - Constructs a set and populates it from a raw array.

### Modification

- `bool add(K key)`
    - Adds an element to the set. Returns `true` if the key was already present, `false` otherwise.
- `void addFrom(const HashSet<K> &other)`
    - Adds all elements from another `HashSet`.
- `bool remove(K key)`
    - Removes the specified key from the set. Returns `true` if it was found and removed.
- `void clear()`
    - Removes all elements from the set.

### Access and Information

- `bool contains(K key) const`
    - Returns `true` if the key is present in the set.
- `int size() const`
    - Returns the number of unique elements in the set.
- `int getCapacity() const`
    - Returns the total capacity of the internal storage block.
- `ArrayList<K> toArrayList() const`
    - Returns an `ArrayList` containing all elements from the set.

---

## Performance Considerations

Like [[HashMap]], `HashSet` uses a single block of memory for keys and presence mask, ensuring excellent cache
performance. It is generally the preferred set implementation for performance unless elements need to be stored in a
sorted order; for that see [[ArraySet]].
