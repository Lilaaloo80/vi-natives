---
ns: VEHICLE
aliases: ["_SET_VEHICLE_HORN_PATTERN"]
confidence: rage.tools iter1-high
---
## _PLAY_VEHICLE_HORN_PATTERN

```c
// 0x78E49D9AE5D899D9
void _PLAY_VEHICLE_HORN_PATTERN(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C5A0",
 "calls": 44,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C5A0(impl 0x4aa5880) stops horn (SharedBy7_StopVehicleHorn) then dispatches HORN event 0x3E34681F with patternHash ('aggressive','DEFAULT','Urgent','blip'); sibling of 0x7301. Restores _PLAY_ verb from forced _SET_ in true O..P band (PedDrops..Raise)."
}
```
