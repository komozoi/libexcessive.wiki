---
title: "Map: Key-Value Interface"
description: "The core interface for all map-based data structures in libexcessive, providing key-based lookup and storage."
keywords: "map, interface, c++, data structures"
category: "Data Structures"
---

# Map: Key-Value Interface

`Map` is a base template interface for collections that store key-value pairs. It provides common functionality for
retrieving, adding, and removing elements by their keys.

## Features

- **Key-Value Pair Access**: Store and retrieve values using keys of type `K`.
- **Flexible Lookup**: Supports returning direct values, default values, or pointers to values.
- **Iteration Support**: Inherits from `Container` and supports iterating over `MapElement<K, T>` pairs.

## API Reference

### Access and Retrieval

- `virtual T get(K key) const = 0`
    - Returns the value associated with `key`.
- `virtual T getOrDefault(K key, T defaultValue) const = 0`
    - Returns the value associated with `key`, or `defaultValue` if not found.
- `virtual T *getPtr(K key) = 0`
    - Returns a pointer to the value for `key`, or `nullptr` if not present.
- `virtual bool hasKey(K key) const = 0`
    - Returns `true` if the map contains the specified key.

### Modification

- `virtual T& put(K key, const T& value) = 0`
    - Associates `value` with `key` in the map.
- `virtual T remove(K key) = 0`
    - Removes the entry for `key` and returns the associated value.
- `virtual bool remove(K key, T& out) = 0`
    - Removes the entry for `key`, stores the value in `out`, and returns `true` if removed.
- `virtual void clear() override = 0`
    - Removes all entries from the map.

### Direct Access (Iterative)

- `virtual MapElement<K, T> getElementAtIndex(long index) = 0`
    - Returns the key-value pair at a specific internal index.
- `virtual MapElement<K, T> getFirst(long &index)`
    - Returns the first element and sets its internal index.

---

## Implementations

The following classes implement the `Map` interface:

- [[HashMap]]
- [[TreeMap]]
