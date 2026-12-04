---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_FORCE_BOAT_SPEED

```c
// 0xE01AA75E6EB59490
void _SET_FORCE_BOAT_SPEED(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F730",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (vehicle, float): boat handling block (boat +0x170 or amphibious +0x1590, helper shared with _REQUEST_BOAT_MOTION_RESET) +0x444 = value, dirty bit 0x20 of +0x4a0; introboatchase passes 0 right after the motion reset. Meaning of +0x444 unread."
}
```
