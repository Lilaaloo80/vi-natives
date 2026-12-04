---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium
---
## _SET_VEHICLE_STUCK_TIMER_LIMITS

```c
// 0xBF127666B81CD656
void _SET_VEHICLE_STUCK_TIMER_LIMITS(Vehicle p0, int onRoofMs, int onSideMs, int hungUpMs, int jammedMs);
```

## Parameters
* **p0**:
* **onRoofMs**:
* **onSideMs**:
* **hungUpMs**:
* **jammedMs**:

## Research
```json
{
 "rva": "0x04A94A20",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Vehicle component (shared with EXPLODE_VEHICLE etc.) stores four values as u16 at +0x20..+0x26; scripts pass (3000,3000,3000,3000) right before ADD_VEHICLE_STUCK_CHECK_WITH_WARP and (8000,8000,8000,20000): the four stuck-timer kinds."
}
```
