---
title: "Logger API Reference"
description: "Comprehensive technical documentation for the LibExcessive Logger and LogEndpoint classes, featuring thread-safe logging and multi-destination support."
keywords: "cpp, logging, thread-safe, Logger, LogEndpoint, file logging"
category: "Utilities"
---

# Logger

This logger is great for simple logging, which need the basic features like writing to a rotating file, filtering by
severity level, timestamping, and tracking the source of the log message.  If you need advanced features like logging
to multiple destinations, you should consider using a specialized logging library.  For most use-cases, this logger
will work wonderfully.

The `Logger` class provides thread-safe logging to the console and a daily-rotating file, with independent log level
filtering for each.

## Technical Overview

The logging system is split into two main components:

1. **Logger**: The central engine that manages the log file, handles log level filtering, and ensures thread safety
   using `std::mutex`.
2. **LogEndpoint**: A lightweight wrapper that provides a convenient API for logging from specific "processes" or
   contexts without needing to pass the process name to every call.

Logging is synchronous and uses `std::lock_guard` to prevent log message interleaving from multiple threads. File I/O is
performed using low-level POSIX `write` and `dprintf` calls, with `syncfs` used to ensure persistence for critical
messages.

## Class: Logger

### Constructor

```cpp
Logger(const char* dir, int fileLevel, int outLevel);
```

Initializes a new `Logger` instance.

- **`dir`**: The directory where log files will be stored. Created if it doesn't exist.
- **`fileLevel`**: Minimum log level for file output.
- **`outLevel`**: Minimum log level for stdout/stderr output.

### Methods

#### `log`

```cpp
void log(int level, const char* process, const char* fmt, ... args);
```

The core logging method.

- **`level`**: The severity level of the message (e.g., `LOG_LEVEL_INFO`).
- **`process`**: A string identifying the source context of the log message.
- **`fmt`**: A `printf`-style format string.
- **`args`**: Arguments for the format string.

**Behavior**:

- Filters messages based on `fileLevel` and `outLevel`.
- Prepends a timestamp and metadata: `[YYYY-MM-DD HH:MM:SS : [LEVEL] PROCESS | MESSAGE]`.
- Output is routed to `stdout` (levels < ERROR) or `stderr` (levels >= ERROR).
- Synchronizes with `syncfs` after writing to ensure data is flushed to disk.

## Class: LogEndpoint

### Constructor

```cpp
LogEndpoint(Logger& log, const char* process);
```

Creates an endpoint associated with a specific `Logger` and process name.

### Logging Methods

All methods accept a `printf`-style format string and optional arguments.

- **`debug(const char* fmt, ...)`**: Logs at `LOG_LEVEL_DEBUG`.
- **`info(const char* fmt, ...)`**: Logs at `LOG_LEVEL_INFO`.
- **`warning(const char* fmt, ...)`**: Logs at `LOG_LEVEL_WARN`.
- **`error(const char* fmt, ...)`**: Logs at `LOG_LEVEL_ERROR`.
- **`critical(const char* fmt, ...)`**: Logs at `LOG_LEVEL_CRIT`.

## Log Levels

The following levels are defined in `Logger.h`:

- `LOG_LEVEL_DEBUG` (0)
- `LOG_LEVEL_INFO` (1)
- `LOG_LEVEL_WARN` (2)
- `LOG_LEVEL_ERROR` (3)
- `LOG_LEVEL_CRIT` (4)

## Usage Example

```cpp
#include "Logger.h"

// Initialize logger: logs to "logs/" directory,
// File logs everything (DEBUG+), Console logs INFO+.
Logger globalLogger("logs", LOG_LEVEL_DEBUG, LOG_LEVEL_INFO);

// Create an endpoint for the "Network" module
LogEndpoint netLog(globalLogger, "Network");

void startServer() {
    netLog.info("Starting server on port %d...", 8080);
    
    if (/* error condition */) {
        netLog.error("Failed to bind port: %s", "Address already in use");
    }
}
```

## How it Works

### File Management

The `Logger` automatically generates a filename based on the current date (e.g., `logs/2023-10-27.txt`). If the file
already exists, it appends new entries.

On instantiation, it writes a "Log started" banner to the file, and writes a "Log closed" banner when the logger is
destroyed.  This makes it easy to determine important details when something goes wrong:
 - Did the program terminate prematurely, or was the logger destroyed?
 - Am I seeing all of the logs produced, or was something not flushed?
 - Are log messages repeating, or is my program restarting?

### Thread Safety

Every call to `log()` is protected by a `std::mutex` member in the `Logger` class. This ensures that even if multiple
`LogEndpoint` instances across different threads log simultaneously, the resulting log file and console output remain
coherent and uncorrupted.

### Output Routing

- **Console**: Messages are written to file descriptor `1` (stdout) or `2` (stderr). Errors and Critical failures always
  go to `stderr`.
- **File**: All messages meeting the `fileLevel` threshold are written to the daily log file.
