## Overview

Handles logging for the Template Loader system, supporting multiple log levels, file logging, and formatted output.

## Sections

- [Log Levels](#log-levels)
- [Instance Management](#instance-management)
- [Log Level Control](#log-level-control)
- [Logging Methods](#logging-methods)
- [Formatted Logging](#formatted-logging)
- [Force Logging](#force-logging)
- [Utilities](#utilities)
- [Usage Example](#usage-example)
- [Notes](#notes)

## Log Levels

- `NONE` (0)
- `DEBUG` (1)
- `INFO` (2)
- `WARNING` (3)
- `ERROR` (4)
- `CRITICAL` (5)

## Instance Management

| Function | Description |
|----------|-------------|
| `Log:New()` | Create a new logger instance (singleton). |

## Log Level Control

| Function | Description |
|----------|-------------|
| `Log:GetLogLevel()` | Get the current log level (numeric). |
| `Log:GetLogLevelName()` | Get the current log level as a string. |
| `Log:SetLogLevel(level)` | Set the current log level. |

## Logging Methods

| Function | Description |
|----------|-------------|
| `Log:Log(level, message)` | Log a message at the specified level. |
| `Log:Debug(message)` | Log a debug message. |
| `Log:Info(message)` | Log an info message. |
| `Log:Warning(message)` | Log a warning message. |
| `Log:Error(message)` | Log an error message. |
| `Log:Critical(message)` | Log a critical message. |

## Formatted Logging

| Function | Description |
|----------|-------------|
| `Log:DebugF(formatStr, ...)` | Log a formatted debug message. |
| `Log:InfoF(formatStr, ...)` | Log a formatted info message. |
| `Log:WarningF(formatStr, ...)` | Log a formatted warning message. |
| `Log:ErrorF(formatStr, ...)` | Log a formatted error message. |
| `Log:CriticalF(formatStr, ...)` | Log a formatted critical message. |

## Force Logging

| Function | Description |
|----------|-------------|
| `Log:ForceLog(level, message)` | Log a message at the specified level, ignoring the current log level. |
| `Log:ForceDebug(message)` | Force log a debug message. |
| `Log:ForceInfo(message)` | Force log an info message. |
| `Log:ForceWarning(message)` | Force log a warning message. |
| `Log:ForceError(message)` | Force log an error message. |
| `Log:ForceCritical(message)` | Force log a critical message. |
| `Log:ForceDebugF(formatStr, ...)` | Force log a formatted debug message. |
| `Log:ForceInfoF(formatStr, ...)` | Force log a formatted info message. |
| `Log:ForceWarningF(formatStr, ...)` | Force log a formatted warning message. |
| `Log:ForceErrorF(formatStr, ...)` | Force log a formatted error message. |
| `Log:ForceCriticalF(formatStr, ...)` | Force log a formatted critical message. |

## Utilities

| Function | Description |
|----------|-------------|
| `Log:Stringify(tbl)` | Convert a table to a string for logging. |
| `Log:ClearLogFile()` | Clear the log file if file logging is enabled. |

## Usage Example

```lua
local Log = require("Manifold-TemplateLoader-Log")
local log = Log:New()
log:SetLogLevel(log.LogLevel.DEBUG)
log:Info("This is an info message.")
log:WarningF("Warning: %s", "Something might be wrong")
log:ForceError("This error is always shown")
```

## Notes

- Logging output is printed to the console and optionally to a log file.
- Use the `Force*` methods to log messages regardless of the current log level.
- The logger is a singleton; repeated calls to `Log:New()` return the same instance.
- Log file location and log level can be configured via properties.