---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium
---
## _CAN_VEHICLE_PARTS_BE_DAMAGED

```c
// 0x7E4128590A47CC92
BOOL _CAN_VEHICLE_PARTS_BE_DAMAGED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x02B78A20",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "returns !(damage component +0x2b0 bit 2), the flag 0x763A sets inverted; scripts: if true -> SET_ENTITY_PROOFS, disable petrol tank fires and 0x763A(veh,false)"
}
```
