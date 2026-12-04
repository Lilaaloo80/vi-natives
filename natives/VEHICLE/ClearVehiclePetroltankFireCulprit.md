---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium-official
---
## CLEAR_VEHICLE_PETROLTANK_FIRE_CULPRIT

```c
// 0xD7D7C7A6864E6652
void CLEAR_VEHICLE_PETROLTANK_FIRE_CULPRIT(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7FCE0",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Resolves the vehicle, takes its damage component (42-user getter shared with EXPLODE_VEHICLE) and resets two entity handles at +0xf30 to invalid; scripts call it next to fire checks; the one official name in the window with 2 cells."
}
```
