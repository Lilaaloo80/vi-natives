---
ns: VEHICLE
aliases: ["_SET_VEHICLE_CAN_TAKE_PART_DAMAGE"]
confidence: rage.tools iter2-medium
---
## _SET_VEHICLE_PART_CAN_BE_DAMAGED

```c
// 0x763A381E2860FF6B
void _SET_VEHICLE_PART_CAN_BE_DAMAGED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x02B792C0",
 "calls": 108,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Damage component 0x15 +0x2b0 bit2 = !toggle, read back by 0x7E41 _CAN_VEHICLE_PARTS_BE_DAMAGED (bit2==0); scripts pass false with entity proofs/invincible or once engine damage >0.8. Sorts between 0x4206 and 0x5F3B."
}
```
