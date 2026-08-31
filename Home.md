# prebyte-engine Wiki

[prebyte-engine](https://github.com/Coditary/prebyte-engine) is the C++23 templating core behind [Prebyte](https://github.com/Coditary/Prebyte): parser, compiler, renderer, Lua sandbox, and embed APIs (C++ and C).

Use the **[Prebyte CLI wiki](https://github.com/Coditary/Prebyte/wiki)** for installation, commands, and packaging.

## Pages

### Language

1. [Template Syntax](Template-Syntax)
2. [Builtins](Builtins)
3. [Functions](Functions)
4. [Lua](Lua)
5. [Rules and Settings](Rules-and-Settings)
6. [Examples](Examples)

### Library

1. [C++ API](C++-API)
2. [C API](C-API)
3. [Architecture](Architecture)
4. [Building](Building)

## Quick example

```cpp
#include "PrebyteEngine.h"

prebyte::Prebyte engine;
engine.set_variable("name", "Ada");
std::string output = engine.process("Hello {{ name }}\n");
```

```txt
{{ fn greet(name) }}Hello {{ name }} from {{ __OS__ }}{{ endfn }}
{{ greet("Ada") }}
```
