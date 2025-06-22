## Overview

Manages template discovery, loading, initialization, and file operations for templates and their settings/scripts.

---

## Key Functions

| Function | Description |
|----------|-------------|
| `Manager:New()` | Create a new manager instance. |
| `Manager:GetScriptExtension()` | Get the script file extension (default: `.CEA`). |
| `Manager:GetLuaExtension()` | Get the Lua settings file extension (default: `.Settings.lua`). |
| `Manager:GetTemplateFolder()` | Get the template folder path. |
| `Manager:NormalizePath(path)` | Normalize a file path (forward slashes, no trailing slashes). |
| `Manager:DiscoverTemplates()` | Scan the template folder for available templates. Returns a table of templates. |
| `Manager:LoadSettings(settingsPath)` | Load template settings from a Lua file. |
| `Manager:LoadScript(scriptPath)` | Load a template script file. |
| `Manager:LoadFileSafely(templateName, settingsPath, scriptPath)` | Load both settings and script for a template, handling errors. |
| `Manager:InitTemplate(templateName)` | Initialize a template and return its script content. |

---

## Usage Example

```lua
local Manager = require("Manifold-TemplateLoader-Manager")
local manager = Manager:New()
local templates = manager:DiscoverTemplates()
for _, t in ipairs(templates) do
    print(t.name)
end

local folder = manager:GetTemplateFolder()
print("Templates are stored in:", folder)
```

---

## Notes

- Paths are always normalized to use forward slashes for compatibility.
- Template discovery and loading rely on the file system and LuaFileSystem (lfs).
- Error handling and logging are performed for most actions.
- Use `LoadFileSafely` to robustly load both settings and scripts for a template.