---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium-official
---
## SET_PLANE_TURBULENCE_MULTIPLIER

```c
// 0x7BD652D27F35005D
void SET_PLANE_TURBULENCE_MULTIPLIER(Vehicle p0, float multiplier, BOOL applyToAi);
```

## Parameters
* **p0**:
* **multiplier**:
* **applyToAi**:

## Research
```json
{
 "rva": "0x04A90ED0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Planes only (type +0xfa == 1); value clamped 0..1 stored in control component +0x128 and, when the bool is set, also in a second component +0x334; introboatchase passes 0; official GTA V name sorts in the window, extra bool vs GTA V"
}
```
