Welcome to the **Manifold Template Loader** documentation hub!  
This project is a modular, Lua-based system for Cheat Engine, designed to streamline the creation, management, and use of script templates for memory manipulation and automation.

---

## 📚 Quick Navigation

- [Overview](#overview)
- [Installation](#installation)
- [Modules & API Reference](#modules--api-reference)
- [Configuration](#configuration)
- [Usage](#usage)
- [Logging](#logging)
- [Template Management](#template-management)
- [Error Handling](#error-handling)
- [License](#license)
- [Contributing](#contributing)

---

## Overview

The Manifold Template Loader provides a structured approach to handling Cheat Engine script templates, memory operations, and logging.  
It is built for extensibility, maintainability, and ease of use for both script authors and advanced users.

---

## Installation

1. **Download** the latest release from the repository.
2. **Extract** all files to your Cheat Engine autorun directory:
   ```
   C:\Program Files\Cheat Engine 7.5\autorun\Manifold-TemplateLoader-Modules\
   ```
3. **Dependencies:** Ensure [LuaFileSystem (lfs)](https://keplerproject.github.io/luafilesystem/) is available.

---

## Modules & API Reference

- [Log Module](wiki/Manifold-TemplateLoader-Log)  
  Logging utilities, log levels, and file logging.

- [Memory Module](wiki/Manifold-TemplateLoader-Memory)  
  Memory utilities, instruction analysis, and injection info.

- [Manager Module](wiki/Manifold-TemplateLoader-Manager)  
  Template discovery, loading, and initialization.

- [Loader Module](wiki/Manifold-TemplateLoader-Loader)  
  Orchestrates template loading, configuration, and menu integration.

- [Json Module](wiki/Manifold-TemplateLoader-Json)  
  JSON encoding/decoding for configuration and data.

- [File Module](wiki/Manifold-TemplateLoader-File)  
  File and directory operations.

---

## Configuration

Configuration is managed via a JSON file:  
`C:\Program Files\Cheat Engine 7.5\autorun\Manifold-TemplateLoader-Modules\Manifold-TemplateLoader-Config.json`

**Example:**
```json
{
    "Logger": {
        "Level": "INFO",
        "LogToFile": true
    },
    "InjectionInfo": {
        "LineCount": 3,
        "RemoveSpaces": true,
        "AddTabs": true,
        "AppendToHookName": "Hook"
    }
}
```

---

## Usage

**Basic Usage:**
```lua
local Loader = require("Manifold-TemplateLoader-Loader")
local loader = Loader:New()
loader:LoadTemplates()
loader:AttachMenuToForm()
```
See [Usage Examples](#usage) and each module's documentation for more details.

---

## Logging

Track operations, errors, and debugging info using the [Log Module](Docs/Manifold-TemplateLoader-Log.md).

---

## Template Management

Discover, load, and initialize templates using the [Manager Module](Docs/Manifold-TemplateLoader-Manager.md).

---

## Error Handling

All modules provide error logging and safe file/memory operations.  
Use the logging system to capture and review errors.

---

## License

This project is licensed under the MIT License.  
See the [LICENSE](LICENSE) file for details.

---

## Contributing

Contributions are welcome!  
- Fork the repository
- Create a feature or bugfix branch
- Submit a pull request with a clear description

---

For detailed API documentation, see the [Docs](Docs/) folder or the links