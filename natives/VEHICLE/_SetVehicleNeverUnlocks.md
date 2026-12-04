---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_VEHICLE_NEVER_UNLOCKS

```c
// 0xEF7185CF3B34C7C6
void _SET_VEHICLE_NEVER_UNLOCKS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A93F00",
 "calls": 118,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: same comp 0x12 flags +0x10 bit 12 (notify 0xc), twin of 0xE0EF bit 13; WOULD_STEAL masks 0x1004; set 1 after SET_VEHICLE_DOORS_LOCKED(5/7), cleared with 0xE0EF. 0x4ED3 tests bits 12|13. Noun guessed."
}
```
