---
ns: VEHICLE
aliases: ["_SET_VEHICLE_DENT_RESISTANT", "_SET_VEHICLE_DETONATION_MODE"]
confidence: rage.tools iter1-medium
---
## _SET_VEHICLE_DESTRUCTION_MODE

```c
// 0x0EF09C0BCE05C4AD
void _SET_VEHICLE_DESTRUCTION_MODE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A929E0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A929E0->144a9e300: vehicle comp 144db7a10 sets +0x298/+0x279/+0x281/+0x282=toggle, deform scale +0x284, part-damage cb 140be6c90; dirtracerfinale sets 1 on race cars & 0x9EDAAB12 pairs with tyre/wheel/deform. Not GTA5 1-arg nullsub SET_VEHICLE_DETONATION_MODE."
}
```
