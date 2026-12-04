---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _FORCE_AI_INCAPACITATION

```c
// 0xCE9DC6B2D62696E0
BOOL _FORCE_AI_INCAPACITATION(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BC9EA0",
 "calls": 22,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "puts ped in injured state (FUN_142b82f30) then FUN_142b82b10 applies damage with weapon 0x5875B5DC down to the injured threshold (reads value shared with _FAKE_SET_PED_LOCO_INJURED); returns ped != null"
}
```
