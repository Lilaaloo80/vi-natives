---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _DISABLE_VEHICLE_SHOT_DAMAGE

```c
// 0x5301BE5AE8740118
void _DISABLE_VEHICLE_SHOT_DAMAGE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A809F0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: bit 5 of the scripted-vehicle flags +0x224 (comp 144db7a10; bit 4 _SHIELD_VEHICLE_PARTS, bit 2 trapped); set on armoured trucks/ambulances beside tyre part parameters. Damage-protection meaning guessed."
}
```
