## Overview

Handles file and directory operations for the Template Loader, including file existence checks, reading, writing, and directory scanning.

---

## Key Functions

| Function | Description |
|----------|-------------|
| `File:New()` | Create a new file utility instance (singleton). |
| `File:Exists(path)` | Check if a file exists at the given path. |
| `File:FolderExists(dir)` | Check if a folder exists at the given directory path. |
| `File:Size(path)` | Get the size (in bytes) of a file. Returns 0 if not found. |
| `File:ReadFile(path)` | Read the entire contents of a file. Throws error if file cannot be opened. |
| `File:WriteFile(path, content)` | Write content to a file. Throws error if file cannot be written. |
| `File:ScanFolder(dir, recursive)` | List all files in a directory. If `recursive` is true, scans subdirectories as well. |

---

## Usage Example

```lua
local File = require("Manifold-TemplateLoader-File")
local file = File:New()

-- Check if a file exists and read its contents
if file:Exists("C:/test.txt") then
    print(file:ReadFile("C:/test.txt"))
end

-- Write to a file
file:WriteFile("C:/output.txt", "Hello, world!")

-- List all files in a directory (non-recursive)
local files = file:ScanFolder("C:/MyFolder", false)
for _, f in ipairs(files) do
    print(f)
end

-- Get file size
local size = file:Size("C:/test.txt")
print("File size:", size)
```

---

## Notes

- All file and directory paths are normalized to use forward slashes.
- Errors are thrown if reading or writing fails; use `pcall` for safe error handling if needed.
- The singleton pattern is used; repeated calls to `File:New()` return the same instance.
- Directory scanning uses