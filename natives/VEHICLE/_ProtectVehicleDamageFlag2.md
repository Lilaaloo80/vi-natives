---
ns: VEHICLE
aliases: ["_PROTECT_ENTITY_FLAG_B", "_SET_VEHICLE_DAMAGE_FLAG_B"]
confidence: rage.tools iter1-medium
---
## _PROTECT_VEHICLE_DAMAGE_FLAG_2

```c
// 0x23A7A4429A41EACE
void _PROTECT_VEHICLE_DAMAGE_FLAG_2(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C710",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C710 calls identical ICF-folded impl 0x4aa5820 as 0x2111 (damage-config flag 0x3e, bit 0x40000000 at +0x14 of comp 0x15); scripts call both back-to-back in 0x9EDAAB12.cs:99391 and planesmugglingdoublecross.cs:5149 w/ SET_DISABLE_SUPERDUMMY. True O..P band."
}
```
