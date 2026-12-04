---
ns: VEHICLE
confidence: rage.tools iter1-high
---
## _IS_VEHICLE_DOOR_BROKEN

```c
// 0xFD52CBFD168644A9
BOOL _IS_VEHICLE_DOOR_BROKEN(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A89F20",
 "calls": 99,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A89F20->0x04aa7a30: resolves CVehicle, door comp looks up doorId (shared with IS_VEHICLE_DOOR_DAMAGED/GET_VEHICLE_DOOR_ANGLE_RATIO) and tests broken/detached flags (+0x58 bit 18 | (+8)+0x18 bit 0); 99 calls. Exact RDR3 community _IS_VEHICLE_DOOR_BROKEN in clean window."
}
```
