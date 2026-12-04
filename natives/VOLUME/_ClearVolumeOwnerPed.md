---
ns: VOLUME
aliases: ["_CLEAR_VOLUME_SCRIPT_OWNERSHIP"]
confidence: rage.tools iter2-medium
---
## _CLEAR_VOLUME_OWNER_PED

```c
// 0x45E4187C92A06196
void _CLEAR_VOLUME_OWNER_PED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7FE00",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Resolves the volume, finds its extension of type 0x147bba034 (same as _SET_VOLUME_OWNER_PED/_GET_VOLUME_PARENT_ENTITY), detaches the owner ref via 14266d5e0 (_SET_VOLUME_OWNER_PED's callee) and frees an empty extension. Scripts call it before re-owning."
}
```
