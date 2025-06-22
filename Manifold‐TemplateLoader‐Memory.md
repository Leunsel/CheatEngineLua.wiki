## Overview

Provides memory-related utilities for Cheat Engine scripting, including instruction analysis, injection info, process/module data, and configuration for template generation.

## Sections

- [Instance Management](#instance-management)
- [Configuration](#configuration)
- [Date & Time](#date--time)
- [Architecture & Environment](#architecture--environment)
- [Hook Data](#hook-data)
- [Selection & Instruction Data](#selection--instruction-data)
- [Original Data](#original-data)
- [Jump Data](#jump-data)
- [Module and Process Data](#module-and-process-data)
- [Processed Data](#processed-data)
- [Finalization](#finalization)
- [Usage Example](#usage-example)
- [Notes](#notes)

## Instance Management

| Function | Description |
|----------|-------------|
| `Memory:New()` | Create a new memory instance. |

## Configuration

| Function | Description |
|----------|-------------|
| `Memory:SetInjInfoLineCount(count)` | Set the number of lines for injection info. |
| `Memory:SetInjInfoRemoveSpaces(remove)` | Set whether to remove spaces in injection info. |
| `Memory:SetInjInfoAddTabs(addTabs)` | Set whether to add tabs in injection info. |
| `Memory:SetAppendToHookName(str)` | Set the string to append to hook names. |
| `Memory:GetConfig()` | Get current configuration values. |

## Date & Time

| Function | Description |
|----------|-------------|
| `Memory:GetCurrentDate()` | Get the current date (YYYY-MM-DD). |
| `Memory:GetCurrentTime()` | Get the current time (HH:MM:SS). |
| `Memory:GetCurrentDateTime()` | Get the current date and time. |

## Architecture & Environment

| Function | Description |
|----------|-------------|
| `Memory:GetDefaultPointerSize()` | Get pointer type and size (`dq`/`dd`, 8/4). |
| `Memory:IsTarget64Bit()` | Check if the target process is 64-bit. |
| `Memory:Is14ByteJump()` | Check if 14-byte jumps are enabled. |

## Hook Data

| Function | Description |
|----------|-------------|
| `Memory:PromptForHookName()` | Prompt the user for a hook name. |
| `Memory:FormatHookName(hookName)` | Format the hook name with the configured suffix. |
| `Memory:GetHookNames()` | Prompt and format the hook name, returning both. |
| `Memory:GetAllocStatement(hookName, hookNameParsed)` | Get the alloc statement for the hook. |

## Selection & Instruction Data

| Function | Description |
|----------|-------------|
| `Memory:IsValidInstructionSize(size, addr)` | Check if instruction size is valid. |
| `Memory:GetInstructionSize(addr)` | Get instruction size at address. |
| `Memory:GetSelection()` | Get the currently selected address. |
| `Memory:GetSelectionSize(addr)` | Get the size of the selected instruction. |

## Original Data

| Function | Description |
|----------|-------------|
| `Memory:GetOpcodes(startAddr, requiredSize)` | Get opcodes for a region. |
| `Memory:GetBytes(startAddr, size)` | Get bytes for a region. |
| `Memory:GetNopPadding(size, minSize)` | Get NOP padding string for alignment. |

## Jump Data

| Function | Description |
|----------|-------------|
| `Memory:GetMinJumpSize()` | Get the minimum jump size (5 or 14). |
| `Memory:GetJumpType()` | Get the jump type (`jmp` or `jmp far`). |
| `Memory:GetJumpSize(addr, minSize)` | Get the jump size for an address. |

## Module and Process Data

| Function | Description |
|----------|-------------|
| `Memory:GetProcessName()` | Get the current process name. |
| `Memory:GetProcessBase()` | Get the base address of the process. |
| `Memory:GetProcessBaseStr()` | Get the process base as a formatted string. |
| `Memory:GetModuleName(addr)` | Get the module name for an address. |
| `Memory:GetModuleBase(addr)` | Get the base address of a module. |
| `Memory:GetModuleBaseStr()` | Get the module base as a formatted string. |

## Processed Data

| Function | Description |
|----------|-------------|
| `Memory:GetAoB()` | Get a unique Array of Bytes (AoB) signature and offset. |
| `Memory:GetRegisterData(instr)` | Extract register and offset from an instruction. |
| `Memory:GetJumpData(addr, jmpSize)` | Get jump-related data (opcodes, bytes, padding, type). |
| `Memory:GetInjectionInfo(addr, lines, removeSpaces)` | Get formatted injection info as a table. |
| `Memory:GetInjectionInfoStr(addr)` | Get formatted injection info as a string. |

## Finalization

| Function | Description |
|----------|-------------|
| `Memory:GetMemoryInfo()` | Get a table with all relevant memory info for template use. |

## Usage Example

```lua
local Memory = require("Manifold-TemplateLoader-Memory")
local mem = Memory:New()
mem:SetInjInfoLineCount(5)
local info = mem:GetMemoryInfo()
print(info.Process, info.Module, info.Address)
```

## Notes

- Many functions rely on Cheat Engine's Lua API (e.g., `getInstructionSize`, `getVisibleDisassembler`, `getAddressSafe`).
- Logging is performed for most actions for debugging and traceability.
- `GetMemoryInfo()` is the main entry point for gathering all relevant data for template generation.