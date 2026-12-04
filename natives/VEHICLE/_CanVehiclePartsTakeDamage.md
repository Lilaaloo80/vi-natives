---
ns: VEHICLE
aliases: ["_CAN_VEHICLE_PARTS_BREAK"]
confidence: rage.tools estimate low
---
## _CAN_VEHICLE_PARTS_TAKE_DAMAGE

```c
// 0xAB22C6F2876507BD
BOOL _CAN_VEHICLE_PARTS_TAKE_DAMAGE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x02B78A80",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: returns !(damage component 0x15 +0x2b0 bit0), the bit 0x5F3B _SET_VEHICLE_PARTS_DAMAGE_ENABLED clears; scripts: if false -> 0x5F3B(veh,1) before damaging bonnet/bumpers. Bit2 getter is _CAN_VEHICLE_PARTS_BE_DAMAGED; sorts after it, before _CLEAR_."
}
```
