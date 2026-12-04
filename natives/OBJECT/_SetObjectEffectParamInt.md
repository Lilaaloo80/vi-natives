---
ns: OBJECT
aliases: ["_SET_OBJECT_ATTRIBUTE_INT"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_OBJECT_EFFECT_PARAM_INT

```c
// 0x76F4E17736ADDD93
void _SET_OBJECT_EFFECT_PARAM_INT(Entity p0, Hash group, Hash p2, int value);
```

## Parameters
* **p0**:
* **group**:
* **p2**:
* **value**:

## Research
```json
{
 "rva": "0x04C170D0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Int twin of 0xF96D/0x95D8: same component and keyed param map, hash-table lookup of group<<32|name, stores the int and marks the entry dirty; one call (smuggler mission) passing a 'mission' hash group"
}
```
