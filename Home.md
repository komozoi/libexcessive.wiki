---
title: "LibExcessive Wiki Home"
description: "High-performance C++ library for data-heavy applications, featuring RAII file I/O, on-disk B-Trees, and fixed-width bigints."
keywords: "cpp, library, performance, btree, bigint, file i/o, mmap"
category: "General"
---

# LibExcessive Wiki

LibExcessive is a high-performance C++ library designed for data-heavy applications. It provides RAII-based file I/O,
on-disk data structures, and efficient memory management utilities.

## Core Features

- **High-Performance I/O**: RAII-based file handles, thread-safe operations, and seamless memory mapping.
- **On-Disk Data Structures**: Persistent B-Trees for efficient storage and retrieval.
- **Fixed-Width Bigints**: Non-allocating large integer arithmetic (128, 256 bits, etc.).
- **Memory Management**: Smart pointers with Copy-on-Write (COW) and custom allocator friendliness.
- **Containers**: Simple, efficient alternatives to standard library containers.

## Documentation Index

### File IO

- [**FdHandle**](FdHandle) - Smart file descriptor management and I/O.
- [**MmapHandle**](MmapHandle) - High-performance memory-mapped I/O.

### On-Disk Data Structures

- [**BTree**](BTree) - Persistent on-disk sorted data structures.
- [**FreeSpaceFile**](FreeSpaceFile) - Managed file space allocation and reuse.

### In-Memory Containers

- [**Container**](Container) - Base interface for all collection classes.
- [**Map**](Map) - Key-value pair collection interface.
- [**Set**](Set) - Unique element collection interface.
- [**HashMap**](HashMap) - High-performance hash map using open addressing.
- [**HashSet**](HashSet) - Fast unique storage based on hashing.
- [**ArraySet**](ArraySet) - Simple array-based unique collection.
- [**LinkedList**](LinkedList) - Doubly linked list implementation.
- [**ArrayList**](ArrayList) - Fast dynamic array with random access.
<!-- - [**TreeMap**](TreeMap) - B-Tree based map for sorted or persistent storage.
- [**Queue**](Queue) - Standard first-in-first-out (FIFO) collection.
- [**PriorityQueue**](PriorityQueue) - Fixed-capacity priority queue.
- [**ShortQueue**](ShortQueue) - Fast priority queue for small datasets. -->

### Other

- [**Bigint**](Bigint) - Fixed-width large integer arithmetic.
- [**Logger**](Logger) - Thread-safe logging system.
- [**sp<T>**](pointer) - Smart pointer
- [**strutil**](strutil) - Performance-oriented string utilities.

