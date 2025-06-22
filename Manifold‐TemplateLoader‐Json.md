## Overview

Provides JSON encoding and decoding in pure Lua for configuration and data exchange within the Manifold Template Loader system.  
This module is a standalone, dependency-free JSON library, supporting both compact and pretty-printed output, as well as strict type handling.

## Author & Source

- **Original Author:** Jeffrey Friedl  
- **Source & Updates:**  
  [https://github.com/Leunsel/Manifold-TemplateLoader](https://github.com/Leunsel/CheatEngineLua/blob/main/Manifold-TemplateLoader/Manifold-TemplateLoader-Modules/Manifold-TemplateLoader-Json.lua)  
  [Original JSON.lua Project](http://regex.info/blog/lua/json)
- **File:**  
  `Manifold-TemplateLoader-Json.lua`  
  *(Located in the `autorun/Manifold-TemplateLoader-Modules/` directory of the repository or Cheat Engine installation.)*

## Key Functions

| Function | Description |
|----------|-------------|
| `JSON:encode(value [, etc, options])` | Encode a Lua table or value as a JSON string. |
| `JSON:encode_pretty(value [, etc, options])` | Encode a Lua table or value as pretty-printed JSON. |
| `JSON:decode(text [, etc, options])` | Decode a JSON string to a Lua table or value. |
| `JSON:newArray(tbl)` | Create a JSON array object from a Lua table. |
| `JSON:newObject(tbl)` | Create a JSON object from a Lua table. |
| `JSON:asNumber(item)` | Wrap a value as a JSON number object. |
| `JSON:forceString(item)` | Force a value to a string (for JSON number objects). |
| `JSON:forceNumber(item)` | Force a value to a number (for JSON number objects). |
| `JSON:new(args)` | Create a new JSON instance with custom options. |

## Usage Example

```lua
local Json = require("Manifold-TemplateLoader-Json")
local json = Json:new()

-- Encode a Lua table to JSON
local data = { foo = "bar", arr = {1, 2, 3} }
local jsonStr = json:encode(data)

-- Decode JSON back to Lua table
local tbl = json:decode(jsonStr)
print(tbl.foo)  -- Output: bar

-- Pretty-print JSON
print(json:encode_pretty(data))
```

## Options

- `pretty` (boolean): Pretty-print output (indentation, newlines).
- `align_keys` (boolean): Align keys in pretty output.
- `indent` (string): Indentation string for pretty output.
- `null` (string): Treat this value as JSON null.
- `stringsAreUtf8` (boolean): Treat Lua strings as UTF-8.
- `decodeNumbersAsObjects` (boolean): Decode numbers as special objects.
- `decodeIntegerStringificationLength` (number): Stringify integers longer than this.
- `decodeDecimalStringificationLength` (number): Stringify decimals longer than this.

## Notes

- This module is a direct adaptation of [JSON.lua by Jeffrey Friedl](http://regex.info/blog/lua/json).
- The license is [Creative Commons CC-BY 3.0](http://creativecommons.org/licenses/by/3.0/deed.en_US).
- The file is included as `Manifold-TemplateLoader-Json.lua` in the Template Loader distribution.
- For advanced usage and options, see the [original documentation](http://regex.info/blog/lua/json).