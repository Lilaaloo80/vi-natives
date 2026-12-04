---
ns: VEHICLE
aliases: ["_IS_VEHICLE_PRESET_MOD_ITEM_FOR_KEY"]
confidence: rage.tools estimate low
---
## _IS_VEHICLE_RECORD_ITEM_FOR_KEY

```c
// 0xD6AEBF3B054E328C
BOOL _IS_VEHICLE_RECORD_ITEM_FOR_KEY(Any p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8A5A0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: item table 14a922f28 (chassis-slot table of 0x6926), item +0x19==1, record +0x18 key resolved and compared with arg 0; twin of _IS_VEHICLE_PRESET_ITEM_FOR_KEY (table f18), wrapped side by side in native.cs. Noun guessed."
}
```
