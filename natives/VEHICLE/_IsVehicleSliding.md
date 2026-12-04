---
ns: VEHICLE
aliases: ["IS_VEHICLE_SPRAYABLE", "_IS_VEHICLE_SNAGGED"]
confidence: rage.tools iter1-medium
---
## _IS_VEHICLE_SLIDING

```c
// 0x72A056E47F0055EC
BOOL _IS_VEHICLE_SLIDING(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8A840",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A8A840->0x04aa6e30: gates on 0x140203f50 (+0x398!=0, shared with _IS_VEHICLE_ROLLED_OVER) then physics comp 0x1450bb780 rel-velocity (0x144e409c0) sq >=1.0; scripts check crash/ram loss of control. Not IS_VEHICLE_SPRAYABLE; window IS_VEHICLE_SIREN_ON..IS_VEHICLE_STOLEN."
}
```
