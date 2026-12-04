---
ns: ENTITY
aliases: ["_0x31FE5F2E6D38E5A1", "_CLEAR_ENTITY_INTERACTION_TYPE"]
confidence: rage.tools r1-medium
---
## _CLEAR_ENTITY_INTERACTION_VARIANT

```c
// 0x31FE5F2E6D38E5A1
void _CLEAR_ENTITY_INTERACTION_VARIANT(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C06340",
 "calls": 10,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Zeroes hash +0x888 of the +0x1e0 interaction record and bit 13 of +0x180: exactly what 0xF96D _SET_ENTITY_INTERACTION_VARIANT sets; _SET_ENTITY_INTERACTION_TYPE writes per-slot +0x188 (cleared by SLOT_TYPE). Fits SLOT_TYPE < x < CLEAR_ENTITY_LAST_DAMAGE."
}
```
