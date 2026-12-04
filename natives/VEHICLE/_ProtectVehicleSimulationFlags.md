---
ns: VEHICLE
aliases: ["SET_VEHICLE_LIVERY"]
confidence: rage.tools estimate low
---
## _PROTECT_VEHICLE_SIMULATION_FLAGS

```c
// 0xED60C59FF0F96510
void _PROTECT_VEHICLE_SIMULATION_FLAGS(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C7D0",
 "calls": 17,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: mask bits 0/1/2 atomically set/clear 0x100/0x800/0x1000 in vehicle flags comp +0x10 (0x100 is the bit 0x06F2 toggles). No livery code; SetVehicleLivery cannot sort ProtectVehiclePlatformState..RaceClear. Demoted."
}
```
