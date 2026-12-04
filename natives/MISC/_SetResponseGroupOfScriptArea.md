---
ns: MISC
aliases: ["_SET_SCRIPT_AREA_AMBIENT_TYPE"]
confidence: rage.tools estimate low
---
## _SET_RESPONSE_GROUP_OF_SCRIPT_AREA

```c
// 0xF2B48E17ABB06A33
void _SET_RESPONSE_GROUP_OF_SCRIPT_AREA(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1A760",
 "calls": 21,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: writes the hash to area ext 0x78 (+8) and ext 0x2d (+0x18), refreshing the area if changed; ext 0x78 +8 is what PED::_GET_RESPONSE_GROUP_OF_PED reads via the ped's area. Scripts set it after _APPLY_PRESET_TO_SCRIPT_AREA, later Hash(empty) or 0"
}
```
