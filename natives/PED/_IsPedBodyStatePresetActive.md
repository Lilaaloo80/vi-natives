---
ns: PED
aliases: ["IS_PED_CARRYING_SOMETHING", "_IS_PED_CARRYING_ITEM", "_IS_PED_CHARACTERISTIC_SET_MATCHED"]
confidence: rage.tools estimate low
---
## _IS_PED_BODY_STATE_PRESET_ACTIVE

```c
// 0x77EB5C9408E69D2F
BOOL _IS_PED_BODY_STATE_PRESET_ACTIVE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCFE40",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: preset record by hash (sorted table 148007aa8) lists (slot,value) pairs; each compared with the ped comp's 31-slot byte table +0x661 (parent chain 14651e630); true if all match. storyhubs gates item interaction on it."
}
```
