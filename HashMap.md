---
title: "HashMap: Fast Key-Value Storage"
description: "A high-performance hash map using open addressing and linear probing for efficient key-value lookups."
keywords: "hashmap, hash, map, performance, c++, cache-friendly"
category: "Data Structures"
---

# HashMap: Fast Hash Map

`HashMap` is a high-performance template implementation of a hash map. It is designed for maximum efficiency, featuring
a cache-friendly memory layout and minimal allocation overhead.

## Characteristics

- **Open Addressing**: Uses open addressing with linear probing for fast lookups.
- **Cache-Friendly**: Keys, values, and presence tracking are stored in separate arrays allocated within a single memory
  block to improve cache locality.
- **High Performance**: Minimal overhead for insertion, retrieval, and deletion, especially when pre-allocated with an
  appropriate capacity.
- **Dynamic Resizing**: Automatically expands and rehashes when the load factor becomes too high.
- **Values Stored Directly**: Keeps the structure efficient, compact, and local, while avoiding allocations.  Note that
  if you need to insert an object of a virtual class, you will need to use a pointer (or smart pointer) type as the
  value.  See [[pointer]] for details on `sp<T>`, libexcessive's smart pointer implementation.

<!--
## Usage Example

```cpp
#include "ds/HashMap.h"
#include <iostream>

void mapExample() {
    HashMap<std::string, int> ages;

    // Adding entries
    ages.put("Alice", 30);
    ages.put("Bob", 25);

    // Efficient lookup
    if (ages.hasKey("Alice")) {
        std::cout << "Alice's age: " << ages.get("Alice") << std::endl;
    }

    // Direct value access
    int* bobAge = ages.getPtr("Bob");
    if (bobAge) (*bobAge)++;

    // Removing entries
    ages.remove("Alice");
}
```  -->

## API Reference

### Constructors

- `HashMap<K, T>(unsigned int capacity = 16, Allocator &allocator = DefaultAllocator::get())`
    - Constructs an empty hash map with the specified initial capacity and optional custom allocator.
    - Note: The allocator API is still WIP, so it is not recommended to use it yet.
- `HashMap<K, T>(const HashMap<K, T> &other)`
    - Copy constructor; performs a deep copy of all elements.

### Modification

- `T& put(K key, const T& value)` / `T& put(K key, T& &value)`
    - Associates the key with the provided value. Replaces the value if the key already exists.
- `T remove(K key)`
    - Removes the entry for `key` and returns the associated value.
- `bool remove(K key, T& out)`
    - Removes the entry for `key`, stores the value in `out`, and returns `true` if successful.
- `void clear()`
    - Removes all elements from the map.

### Access and Information

- `bool hasKey(K key) const`
    - Returns `true` if the map contains the specified key.
- `T get(K key) const`
    - Returns the value associated with `key`. Throws if the key is not found.
- `T getOrDefault(K key, T defaultValue) const`
    - Returns the value associated with `key`, or `defaultValue` if not found.
- `T* getPtr(K key)`
    - Returns a pointer to the value for `key`, or `nullptr` if not present.
- `int size() const`
    - Returns the number of entries currently in the map.
- `int getCapacity() const`
    - Returns the total capacity of the internal storage block.

---

## Memory Layout

The current implementation of `HashMap` optimizes for cache locality by allocating a single block of memory for three
separate arrays:

1. `keys`: Array of keys.
2. `values`: Array of values.
3. `mask`: A bitmask (using `uint64_t` blocks) for presence tracking.

This layout minimizes the number of allocations and keeps related data close together in memory, significantly improving
performance during high-frequency lookups and iterations.  This also will eventually allow in-place vectorized
calculations over hash map elements.
