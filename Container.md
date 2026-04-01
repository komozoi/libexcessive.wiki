---
title: "Container: Base Collection Interface"
description: "The core interface for all data structures in libexcessive, providing unified access and iteration."
keywords: "container, interface, c++, data structures"
category: "Data Structures"
---

# Container: Base Interface

`Container` is designed to be the root template interface for all collection classes in `libexcessive`. It defines a
consistent set of methods for accessing elements, querying size, and performing iteration.

Some classes do not yet implement this interface but are planned to in the future.

## Key Features

- **Unified Iteration**: Supports standard `begin()`/`end()` for range-based for loops.
- **Reverse Iteration**: Integrated support for `rbegin()`/`rend()` via `std::reverse_iterator`.
- **Generic Access**: Provides `getElement(index)` and `find(item)` methods that work across all implementations.
- **State Queries**: Methods like `size()` and `isEmpty()` provide basic information about the collection's state.

## API Reference

### Size and State

- `virtual int size() const = 0`
    - Returns the number of elements in the container.
- `int numUsed() const`
    - An alias for `size()`, provided for backward compatibility.
- `virtual bool isEmpty() const`
    - Returns `true` if the container contains no elements.
- `virtual void clear() = 0`
    - Removes all elements from the container.

### Element Access

- `virtual R getElement(int i)`
    - Returns the element at the specified zero-based index `i`.
    - Throws `std::out_of_range` if the index is invalid.
    - Default implementation is O(N).
- `virtual int find(const T& item)`
    - Searches for the first occurrence of `item`.
    - Returns the index, or -1 if not found.
    - Default implementation is O(N).

### Iterators

`Container` supports several types of iterators for traversing the collection:

- `Iterator begin()` / `Iterator end()`
    - Forward iteration.
- `ConstIterator begin() const` / `ConstIterator end() const`
    - Constant forward iteration.
- `ConstIterator cbegin() const` / `ConstIterator cend() const`
    - Explicit constant forward iteration.
- `reverse_iterator rbegin()` / `reverse_iterator rend()`
    - Reverse iteration.
- `const_reverse_iterator rbegin() const` / `const_reverse_iterator rend() const`
    - Constant reverse iteration.
- `const_reverse_iterator crbegin() const` / `const_reverse_iterator crend() const`
    - Explicit constant reverse iteration.

---

## Implementations

The following classes already implement the `Container` interface:

- [[ArrayList]]
- [[LinkedList]]
- [[Map]] (and its implementations like [[HashMap]] and [[TreeMap]])
- [[Set]] (and its implementations like [[HashSet]] and [[ArraySet]])
