---
ns: VEHICLE
aliases: ["_SET_MIN_FUEL_LEVEL"]
confidence: rage.tools iter2-medium
---
## _SET_MIN_PETROL_LEVEL_FRACTION

```c
// 0x6B5AE56CDDA2D72A
void _SET_MIN_PETROL_LEVEL_FRACTION(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A905B0",
 "calls": 19,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Petrol comp slot 0x12: each tank {capacity,level,fraction} gets fraction=clamp(v,0,1) and level=max(level,fraction*capacity). Scripts pass 0.05 next to _SET_PETROL_LEVEL_FRACTION, whose noun it shares. SetMaxHeli < SetMin < SetMission."
}
```
