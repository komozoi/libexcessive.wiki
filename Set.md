---
title: "Set: Unique Elements Interface"
description: "The core interface for all set-based data structures in libexcessive, ensuring no duplicate elements."
keywords: "set, interface, unique, c++, data structures"
category: "Data Structures"
---

# Set: Unique Elements Interface

`Set` is a base template interface for collections that store unique elements. It provides methods for adding, removing,
and checking for the existence of elements.

## Features

- **Unique Elements**: Ensures that no duplicate elements are stored within the collection.
- **Efficient Lookup**: Optimized for checking the presence of elements.
- **Iteration Support**: Inherits from `Container` and supports traversing elements in the set.

## API Reference

### Modification

- `virtual bool add(T item) = 0`
    - Adds an element to the set. Returns `true` if the element was already present.
- `virtual void addMany(const T *values, int count)`
    - Adds multiple elements from a raw array.
- `virtual bool remove(T key) = 0`
    - Removes the specified element from the set. Returns `true` if removed.
- `virtual void clear() override = 0`
    - Removes all elements from the set.

### Access and Querying

- `virtual bool contains(T query) const = 0`
    - Returns `true` if the set contains the specified element.
- `virtual int size() const = 0`
    - Returns the number of unique elements in the set.

---

## Implementations

The following classes implement the `Set` interface:

- [[HashSet]]
- [[ArraySet]]
