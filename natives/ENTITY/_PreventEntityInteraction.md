---
ns: ENTITY
aliases: ["_PREVENT_ENTITY_FROM_BEING_LOOTED", "_PREVENT_ENTITY_CULLING"]
confidence: rage.tools iter2-medium
---
## _PREVENT_ENTITY_INTERACTION

```c
// 0xFB52909D66F4178B
void _PREVENT_ENTITY_INTERACTION(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C0FDC0",
 "calls": 24,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Adds (TRUE) or removes the entity's pool handle in hash set 1478b0060; checker 142800d50 makes the interactive-focus scans (pools 149e24f60/58, lock shared with _REGISTER_*_INTERACTIVE_FOCUS) skip it. Scripts pair TRUE with _REMOVE_ENTITY_FROM_ENTITY_MASK."
}
```
