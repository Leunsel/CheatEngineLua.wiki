## Overview

Orchestrates template loading, configuration, menu integration, template compilation, and runtime environment setup for the Manifold Template Loader system.

---

## Sections

- [Configuration Management](#configuration-management)
- [Template Management](#template-management)
- [Template Compilation](#template-compilation)
- [Menu Integration](#menu-integration)
- [Environment Utilities](#environment-utilities)
- [Usage Example](#usage-example)
- [Notes](#notes)

---

## Configuration Management

| Function | Description |
|----------|-------------|
| `Loader:LoadConfig()` | Load configuration from JSON file. |
| `Loader:SaveConfig()` | Save current configuration to JSON file. |
| `Loader:CreateConfig()` | Create and save a default configuration file. |
| `Loader:ApplyLoggerConfig()` | Apply logger settings from configuration. |
| `Loader:ApplyInjectionInfoConfig()` | Apply injection info settings from configuration. |

---

## Template Management

| Function | Description |
|----------|-------------|
| `Loader:LoadTemplates()` | Register all discovered templates. |
| `Loader:RegisterTemplate(template)` | Register a single template with Cheat Engine. |
| `Loader:UnregisterTemplate(caption)` | Unregister a template by caption. |
| `Loader:UnloadTemplates()` | Unregister all templates. |
| `Loader:ReloadTemplates()` | Reload all templates from disk. |
| `Loader:ReloadDependencies()` | Reload all core modules and dependencies. |

---

## Template Compilation

| Function | Description |
|----------|-------------|
| `Loader:GetTemplateScript(template, script, sender)` | Compile and apply a template script. |
| `Loader:CompileHeaderTemplate(env)` | Compile the header template for use in scripts. |
| `Loader:CompileFile(path, env)` | Compile a template file with the given environment. |
| `Loader:Append(builder, text, code)` | Append text or code to the template builder. |
| `Loader:RunBlock(builder, text)` | Process and append a template code block. |
| `Loader:Compile(template, env)` | Compile a template string with the given environment. |
| `Loader:ApplyCompiledTemplate(compiledTemplate, script)` | Insert compiled template into the script editor. |
| `Loader:GenerateTemplateScript(template, script, sender)` | Generate and apply a script from a template (alias for `GetTemplateScript`). |

---

## Menu Integration

| Function | Description |
|----------|-------------|
| `Loader:SetupLoggerMenu(parent, indices)` | Add logger settings menu to the parent menu. |
| `Loader:SetupInjectionInfoMenu(parent)` | Add injection info settings menu to the parent menu. |
| `Loader:SetupMenu(form)` | Add the Template Loader menu to the Cheat Engine form. |
| `Loader:AttachMenuToForm()` | Attach the Template Loader menu to the Auto Assembler form at runtime. |

---

## Environment Utilities

| Function | Description |
|----------|-------------|
| `Loader:New()` | Create a new loader instance and load configuration. |
| `Loader:GetEnvironment()` | Get the runtime environment table for template execution. |

---

## Usage Example

```lua
local Loader = require("Manifold-TemplateLoader-Loader")
local loader = Loader:New()
loader:LoadTemplates()
loader:AttachMenuToForm()
```

---

## Notes

- The loader manages configuration, template registration, and menu integration for Cheat Engine.
- Template compilation supports embedded Lua code blocks using `<% ... %>` and output blocks using `<< ... >>`.
- Logger and injection info settings are configurable via the menu and saved to a JSON file.
- Use `ReloadDependencies` to reload all core modules without restarting Cheat Engine.
- The loader is a singleton; repeated calls to `Loader:New()` return the same