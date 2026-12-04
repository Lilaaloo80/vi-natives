---
ns: VEHICLE
aliases: ["_GET_VEHICLE_TRAILER_PARENT_VEHICLE"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_VEHICLE_TOWING_VEHICLE

```c
// 0x4A445400B6B64704
BOOL _GET_VEHICLE_TOWING_VEHICLE(Vehicle p0, Any* outVehicle);
```

## Parameters
* **p0**:
* **outVehicle**:

## Return value

## Research
```json
{
 "rva": "0x04A871D0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Attachment component +0x40 entity (set by ATTACH_VEHICLE_TO_TRAILER/tow truck) written as handle, true if attached; a script passes the result as tow truck to DETACH_VEHICLE_FROM_TOW_TRUCK(result, vehicle)."
}
```
