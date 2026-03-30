---
title: "String Utilities Reference"
description: "High-performance string manipulation utilities for LibExcessive, including hex parsing, formatting, and memory-efficient concatenations."
keywords: "cpp, string utility, hex parsing, hexdump, concatf"
category: "Utilities"
---

# String Utilities

The `strutil` header provides a collection of performance-oriented string manipulation functions designed for low-level
systems programming. These utilities focus on minimizing allocations and providing efficient conversions between numeric
and string representations.

## Characteristics

- **Performance-Oriented**: Implemented mostly as `static inline` functions to reduce function call overhead.
- **Low Memory Footprint**: Prioritizes raw buffer manipulation and `std::string_view` to avoid unnecessary
  `std::string` allocations.
- **$O(N)$ Construction**: Concatenation functions return a pointer to the end of the written string, allowing for
  efficient sequential operations.
- **No Dependencies**: Relies only on standard C/C++ libraries and provides standalone implementations for common tasks.

## Usage Example

### Hex Parsing and Formatting

```cpp
#include "strutil.h"
#include <iostream>

void example() {
    // Parsing
    uint32_t val = parseHexStr32("0xDEADBEEF");
    
    // Formatting to buffer
    char buffer[256] = "Log: ";
    char* end = concatf(buffer, "Value is ");
    end = toHex(val, end);
    concatf(end, " (parsed from hex)");
    
    std::cout << buffer << std::endl;
    // Output: Log: Value is 0xdeadbeef (parsed from hex)
}
```

### Hexdump Generation

```cpp
uint8_t data[] = { 0x48, 0x65, 0x6c, 0x6c, 0x6f, 0x20, 0x57, 0x6f, 0x72, 0x6c, 0x64 };
char* dump = formatBinaryDataForHexdump(data, sizeof(data), 8);
printf("%s\n", dump);
free(dump);
```

## API Reference

### `static inline bool isNumber(const std::string_view& s)`

**Arguments:**

- `s`: The `std::string_view` to validate.

**Return Value:**

Returns `true` if the string is non-empty and consists entirely of decimal digits (`0-9`). Otherwise, returns `false`.

**Description:**

Checks if the given string view represents a valid positive integer in decimal format.

### `static inline uint8_t parseHexDigit(char c)`

**Arguments:**

- `c`: The character to parse.

**Return Value:**

Returns the numeric value (0-15) of the hex digit. If the character is not a valid hexadecimal digit, returns `255`.

**Description:**

Converts a single hexadecimal character (case-insensitive) to its corresponding 4-bit integer value.

### `static inline uint32_t parseHexStr32(std::string_view s)`

**Arguments:**

- `s`: The hex string to parse.

**Return Value:**

Returns the parsed `uint32_t` value.

**Description:**

Parses a hexadecimal string into a 32-bit unsigned integer. Supports strings with or without the `0x` or `0X` prefix.

### `static inline uint64_t parseHexStr64(std::string_view s)`

**Arguments:**

- `s`: The hex string to parse.

**Return Value:**

Returns the parsed `uint64_t` value.

**Description:**

Parses a hexadecimal string into a 64-bit unsigned integer. Supports strings with or without the `0x` or `0X` prefix.

### `static inline char* toHex(uint64_t value, char* outBuffer)`

**Arguments:**

- `value`: The 64-bit value to convert.
- `outBuffer`: The destination buffer.

**Return Value:**

Returns a pointer to the null terminator of the newly written string in `outBuffer`.

**Description:**

Converts a 64-bit integer into its hexadecimal string representation (prefixed with `0x`). The caller must ensure
`outBuffer` is large enough to hold the result (at least 19 bytes for a full 64-bit value).

### `static inline char* toHex(const uint8_t* data, int size, char* outBuffer)`

**Arguments:**

- `data`: Pointer to the source byte array.
- `size`: The number of bytes to convert.
- `outBuffer`: The destination buffer.

**Return Value:**

Returns a pointer to the null terminator of the newly written string.

**Description:**

Converts a binary data buffer into a continuous hexadecimal string prefixed with `0x`. If `data` is `nullptr`, the
string `"(null)"` is written instead.

### `static inline char* concatf(char* s1, const char* s2, ...)`

**Arguments:**

- `s1`: The destination buffer. Must already contain a null-terminated string.
- `s2`: A `printf`-style format string.
- `...`: Variadic arguments for the format string.

**Return Value:**

Returns a pointer to the new null terminator in `s1`.

**Description:**

Appends a formatted string to the end of an existing string in `s1`. By returning the end of the string, it allows
for $O(N)$ sequential concatenations without re-scanning the buffer.

### `char* formatBinaryDataForHexdump(const uint8_t* data, int size, int columns = -1)`

**Arguments:**

- `data`: Pointer to the binary data to dump.
- `size`: Number of bytes to process.
- `columns`: Number of bytes per row. If `-1`, the entire dump is placed on a single row.

**Return Value:**

Returns a `malloc`-allocated string containing the formatted hex dump. **The caller is responsible for calling `free()`
on this pointer.**

**Description:**

Generates a human-readable hex dump of binary data, including memory offsets and ASCII representations.
It calculates the necessary buffer size, allocates it using `malloc`, and then populates it with a formatted
representation that includes:

1. The memory offset (relative to the start of the data).
2. The hexadecimal values of the bytes.
3. The printable ASCII representation of those bytes (or a `.` if non-printable).

If the number of columns is 16, then the format will very closely match the output of `hexdump -C`.  This makes the
output standardized and familiar.
