---
title: "sp<T>: Smart Pointer with COW Support"
description: "A specialized smart pointer implementation for LibExcessive, featuring reference counting and optional Copy-On-Write (COW) semantics."
keywords: "smart pointer, sp, reference counting, copy-on-write, cow, memory management"
category: "Allocators"
---

# sp<T>: Smart Pointer with COW Support

`sp<T>` is a versatile smart pointer implementation designed for LibExcessive. It provides reference-counted lifecycle
management for objects and supports multiple operational modes, including unique ownership, shared ownership, and
Copy-On-Write (COW) semantics.

**Caution:** The API may change somewhat in the future, but the core functionality and basic interface will remain
stable.  This is because the COW mechanism is currently easy to misuse, and the bugs could be hard to track down, so I
may look for a way to make the API easier to use safely.  This issue is a result of cases where:
- A COW pointer is passed to method A
- Method A passes the COW pointer to method B
- Method A mutates the object
- Programmer expects that the mutation will reflect in method B
- Method B tries to access the object, but gets the original pointer instead, and silently miscalculates the result

The solution to this issue is to only pass pointers after all mutations have been completed.  This is probably just
a better practice overall, regardless of pointer type or implementation.  If you need to track the same data in multiple
places, ensure the pointers are shared first by calling `.mut()`.

## Characteristics

- **Multiple Ownership Models**: Supports `UNIQUE`, `SHARED`, and `COPY_ON_WRITE` pointer types.
- **Copy-On-Write (COW)**: Efficiently shares data until a mutation is requested, at which point a deep copy is
  automatically performed.
- **Minimal Overhead**: Uses a single allocation for both the control block (`sp_pointer_details_t`) and the managed
  object.
- **Thread-Safe Reference Counting**: Uses `std::atomic` for reference counting, ensuring safe sharing across threads.
- **RAII Lifecycle**: Automatically destroys the managed object and frees memory when the last reference is dropped.

## SpPointerType Enum

The `SpPointerType` defines how the pointer behaves when copied or mutated:

- `UNIQUE`: The pointer is intended to be the sole owner. Copying a `UNIQUE` pointer converts it to `COPY_ON_WRITE`.
- `SHARED`: Standard shared ownership. Multiple pointers share the same object.
- `COPY_ON_WRITE`: Sharing is permitted, but any call to `mut()` will trigger a deep copy if there are other references.
- `NULLPTR`: Represents an empty pointer.

## Usage Example

### Basic Shared Ownership

```cpp
#include "alloc/pointer.h"
#include <iostream>

struct Data {
    int value;
    Data(int v) : value(v) {}
};

void example() {
    auto p1 = sp<Data>::create(42);
    auto p2 = p1; // p1 was UNIQUE, now p1 and p2 are COPY_ON_WRITE
    
    std::cout << p1->value << std::endl;
}
```

### Copy-On-Write (COW)

```cpp
void cow_example() {
    sp<Data> original(42);
    sp<Data> copy = original; // Both point to the same instance
    
    // Mutation triggers a copy because it's in COW mode
    copy.mut().value = 100;
    
    std::cout << "Original: " << original->value << std::endl; // Output: 42
    std::cout << "Copy: " << copy->value << std::endl;         // Output: 100
}
```

## API Reference: sp<T>

### `sp()` / `sp(std::nullptr_t)`

**Description:**

Constructs an empty `sp` instance (null pointer).

### `template<typename... Args> explicit sp(SpPointerType type, Args&&... args)`

**Arguments:**

- `type`: The initial `SpPointerType` (e.g., `UNIQUE`, `SHARED`).
- `args`: Arguments to be forwarded to the constructor of `T`.

**Description:**

Allocates memory for a control block and an object of type `T`, then constructs the object using the provided arguments.

### `static sp<T> create(Args&&... args)`

**Arguments:**

- `args`: Arguments for `T`'s constructor.

**Return Value:**

Returns a new `sp<T>` instance with `UNIQUE` pointer type.

**Description:**

A static factory method for creating a new managed object.

### `explicit sp(U&& value)` / `explicit sp(const T& value)`

**Arguments:**

- `value`: The value to initialize the managed object with.

**Description:**

Constructs a `UNIQUE` pointer by copying or moving the provided value into a new managed block.

### `sp(sp&& other)` / `sp& operator=(sp&& other)`

**Description:**

Move constructor and move assignment operator. Transfers ownership from `other` to `this` without changing reference
counts.

### `sp(const sp& other)` / `sp& operator=(const sp& other)`

**Description:**

Copy constructor and copy assignment operator. Increments the reference count. If the source pointer is `UNIQUE`, the
resulting pointers become `COPY_ON_WRITE`.

### `~sp()`

**Description:**

Destructor. Decrements the reference count and destroys the object/frees memory if the count reaches zero.

### `const T* operator->() const` / `const T& operator*() const`

**Return Value:**

Returns a constant pointer or reference to the managed object.

**Description:**

Provides read-only access to the managed object.

### `T& mut()`

**Return Value:**

Returns a mutable reference to the managed object.

**Description:**

Provides mutable access to the object. If the pointer type is `COPY_ON_WRITE` and there are multiple references, this
method performs a **deep copy** of the object before returning the reference, ensuring that other shared instances are
not affected.

### `T* get() const`

**Return Value:**

Returns the raw pointer to the managed object, or `nullptr` if empty.

### `explicit operator bool() const`

**Return Value:**

Returns `true` if the pointer is not null.

### `void reset()`

**Description:**

Releases the current reference and sets the pointer to null.

### `void swap(sp& other)`

**Description:**

Swaps the content and type of two `sp` instances.

### `sp<T> getWritableCopy() const`

**Return Value:**

Returns a new `sp<T>` instance sharing the same object but explicitly marked as `COPY_ON_WRITE`.

**Description:**

Creates a new reference guaranteed to be in COW mode.

### `SpPointerType pointerType() const`

**Return Value:**

Returns the current `SpPointerType`.

## How it Works: Technical Overview

### Memory Layout

`sp<T>` uses a "merged" allocation strategy to minimize heap fragmentation and improve cache locality. Instead of having
a separate pointer to a control block and a pointer to the data, `sp<T>` allocates a single contiguous block of memory.
This block starts with a `sp_pointer_details_t` structure (containing the atomic reference count) followed immediately
by the storage for the object of type `T`.

### Reference Counting

The reference count is managed using `std::atomic<uint32_t>` with memory orders optimized for performance (
`memory_order_relaxed` for increments, `memory_order_acq_rel` for decrements). When the count reaches zero, the
destructor of `T` is manually invoked via `obj->~T()`, and the entire block is freed using global `operator delete`.

### Copy-On-Write (COW) Logic

The COW mechanism is handled primarily in `detach_if_needed()` (invoked by `mut()`).

1. If the pointer type is not `COPY_ON_WRITE`, it is assumed to be either `UNIQUE` or `SHARED`, and no copy occurs.
2. If the type is `COPY_ON_WRITE`, the system checks the reference count.
3. If the count is exactly 1, the current instance is the sole owner, so it can be safely mutated in place.
4. If the count is greater than 1, a new memory block is allocated, the object is copy-constructed from the old
   instance, the reference to the old block is dropped, and the pointer is updated to point to the new, private
   instance. The pointer type is then transitioned to `SHARED` for the new block.
