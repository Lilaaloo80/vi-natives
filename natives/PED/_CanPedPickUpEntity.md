---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _CAN_PED_PICK_UP_ENTITY

```c
// 0xFA97E4101A5D2F1E
BOOL _CAN_PED_PICK_UP_ENTITY(Ped p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BC7270",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "carriable definition of the entity from the carry manager DAT_14ab7f988 (TASK_CARRIABLE path), 141b472d0(ped, entity, def) then ped flag tests 0x3E and 0x18; gamemodes asks it for the player and a world entity"
}
```
