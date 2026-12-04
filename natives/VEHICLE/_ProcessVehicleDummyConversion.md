---
ns: VEHICLE
aliases: ["_PRESERVE_VEHICLE_FULL_PHYSICS", "_SET_VEHICLE_ALLOW_DUMMY_CONVERSION"]
confidence: rage.tools iter1-medium
---
## _PROCESS_VEHICLE_DUMMY_CONVERSION

```c
// 0x06F21BD7CCDA4770
void _PROCESS_VEHICLE_DUMMY_CONVERSION(Vehicle p0, BOOL toggle);
```

## Parameters
* **p0**:
* **toggle**:

## Research
```json
{
 "rva": "0x04A8C650",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C650(impl 0x213b910) atomically sets/clears bit 0x100 at +0x10 of vehicle base flags comp (SharedBy46_SetVehicleLivery); 0x9EDAAB12.cs:99247 passes !p3 right after SET_DISABLE_SUPERDUMMY(veh,p3) and nieauthored.cs passes 1. True O..P band (Preload..Protect)."
}
```
