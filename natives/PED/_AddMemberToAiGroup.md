---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _ADD_MEMBER_TO_AI_GROUP

```c
// 0x4ADBA08B32C26691
void _ADD_MEMBER_TO_AI_GROUP(Entity group, int slot, Ped p2);
```

## Parameters
* **group**:
* **slot**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF0AE0",
 "calls": 479,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "FUN_145b930b0: resolves group and ped, removes the ped from its old group (helper shared with _REMOVE_MEMBER_FROM_AI_GROUP), stores the group handle at ped component +0x1664, fills member slot (stride 0x18, -1 = first free) and posts an event; scripts add PLAYER_PED_ID at slot 0"
}
```
