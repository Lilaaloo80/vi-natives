---
ns: VEHICLE
confidence: rage.tools iter2-medium
---
## _IS_MOD_ITEM_FOR_CHASSIS_SLOT

```c
// 0x6926DC255AACE5BE
BOOL _IS_MOD_ITEM_FOR_CHASSIS_SLOT(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A890D0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Item table 14a922f28 record +0x10 slot list (+0x34 count, 0x40-byte entries) contains 0xD418625E = joaat(\"chassis\"); scripts take the first chassis item of an array. Window IsModInstalledOnVehicle<x<IsNitrousActive."
}
```
