---
ns: VEHICLE
aliases: ["_GET_VEHICLE_SURFACE_DAMAGE_RATIO", "_GET_VEHICLE_PART_RECEIVED_DAMAGE"]
confidence: rage.tools estimate low
---
## _GET_VEHICLE_PART_RELATIVE_DAMAGE_TOTAL

```c
// 0xB682036E53B403BE
float _GET_VEHICLE_PART_RELATIVE_DAMAGE_TOTAL(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x02B78F90",
 "calls": 29,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: float at damage component +0x68 (body level +0x6c, engine level +0x70); scripts test >0.1 beside engine/body levels. Exec sorts RAW_DAMAGE < x < RELATIVE_DAMAGE, so name must start GetVehiclePartR; 'total' is a guess."
}
```
