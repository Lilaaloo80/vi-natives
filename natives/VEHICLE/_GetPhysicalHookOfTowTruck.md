---
ns: VEHICLE
aliases: ["_GET_PHYSICAL_ATTACHED_TO_VEHICLE_SLOT"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_PHYSICAL_HOOK_OF_TOW_TRUCK

```c
// 0xFE34BDA9FCF6B6B6
Entity _GET_PHYSICAL_HOOK_OF_TOW_TRUCK(Vehicle p0, int index);
```

## Parameters
* **p0**:
* **index**:

## Return value

## Research
```json
{
 "rva": "0x04A85500",
 "calls": 18,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "CVehicle, requires the tow component (0x2D, _VEHICLE_IS_TOW_TRUCK check) +0xd8 list of 0x290-byte entries; returns the entity at +0x78 of entry index (-1 = first present); scripts bind it as \"towhook\"/\"hook\" in anim scenes"
}
```
