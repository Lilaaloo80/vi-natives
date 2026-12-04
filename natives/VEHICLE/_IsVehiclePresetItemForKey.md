---
ns: VEHICLE
confidence: rage.tools iter2-medium
---
## _IS_VEHICLE_PRESET_ITEM_FOR_KEY

```c
// 0x68495DFA15517D68
BOOL _IS_VEHICLE_PRESET_ITEM_FOR_KEY(Any p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8A4E0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Binary search of item table 14a922f18 by id +0x20; true when item +0x19==1 and its 64-bit key +0x28 equals arg 0. Twin of _IS_VEHICLE_RECORD_ITEM_FOR_KEY (table f28); native.cs wraps both. Window IsVehicleOnAllWheels..SearchlightOn."
}
```
