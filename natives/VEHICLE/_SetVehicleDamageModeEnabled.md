---
ns: VEHICLE
aliases: ["_SET_VEHICLE_DAMAGE_PROOF"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_DAMAGE_MODE_ENABLED

```c
// 0xF1A556FF345A1F7A
void _SET_VEHICLE_DAMAGE_MODE_ENABLED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A92750",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: settings byte +0x279 = toggle via the DAMAGE_SCALES setter; _SET_VEHICLE_DESTRUCTION_MODE also sets +0x279 true, and scripts set it 1 right after 0x09BC(1), so not a proof flag. Noun a guess."
}
```
