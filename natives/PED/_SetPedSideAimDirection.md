---
ns: PED
aliases: ["_SET_PED_PREFERRED_TRANSPORT_SEAT"]
confidence: rage.tools estimate low
---
## _SET_PED_SIDE_AIM_DIRECTION

```c
// 0xC86FEA3B3089418C
void _SET_PED_SIDE_AIM_DIRECTION(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C3A50",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes the int at ped comp 0x33 (+0x1098 record) +0x420; antiquechase passes 22 when the target is on the right, 20 on the left, with config flag 757; -1 resets. Consumer untraced; noun a guess. Window SET_PED_DESIRED_MOVE_BLEND_RATIO..SET_RADAR_ZOOM."
}
```
