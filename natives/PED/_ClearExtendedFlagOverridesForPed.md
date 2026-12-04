---
ns: PED
aliases: ["_CLEAR_ENTER_VEHICLE_FLAGS_FOR_PED"]
confidence: rage.tools iter1-medium
---
## _CLEAR_EXTENDED_FLAG_OVERRIDES_FOR_PED

```c
// 0x25AB50A437E9F166
void _CLEAR_EXTENDED_FLAG_OVERRIDES_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC7990",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04BC7990->144beeb60 zeroes qword +0x2f0 (+0x2f0/+0x2f4 override bitset) on ped comp 0x20 (144eda820, sibling of getter 0X25561F473062A7F5 & setter 0X1EA21DD31BB8EA95); clubmeet & arcadegamesurvivor call during flag/combat resets. Sorts before CLEAR_FACIAL_IDLE_ANIM_OVERRIDE."
}
```
