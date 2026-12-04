---
ns: VEHICLE
aliases: ["_IS_VEHICLE_BROUGHT_TO_HALT", "_IS_VEHICLE_BEING_BROUGHT_TO_HALT"]
confidence: rage.tools iter1-official
---
## IS_VEHICLE_BEING_BROUGHT_TO_HALT

```c
// 0xFC25F193BFBAD843
BOOL IS_VEHICLE_BEING_BROUGHT_TO_HALT(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A89E60",
 "calls": 126,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A89E60->0x04aa7ae0: GTA V official (Vehicle)->BOOL; resolves CVehicle, comp 0x144db7a10 checks halt controller +0x4a8!=0 and byte +0x4f!=0 (set by BRING_VEHICLE_TO_HALT helper 0x143d55610). Clean window IS_VEHICLE_ATTACHED_TO_TRAILER..IS_VEHICLE_DOOR_DAMAGED. [RDR2 same native: _IS_VEHICLE_BROUGHT_TO_HALT] [RDR2 sa"
}
```
