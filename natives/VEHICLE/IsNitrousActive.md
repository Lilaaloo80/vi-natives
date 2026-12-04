---
ns: VEHICLE
aliases: ["_IS_PARKED_VEHICLE", "_IS_NITROUS_ACTIVE"]
confidence: rage.tools iter1-official
---
## IS_NITROUS_ACTIVE

```c
// 0x6A3A984C13B3B0E7
BOOL IS_NITROUS_ACTIVE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A89130",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A89130->0x04aa8320: GTA V official (Vehicle)->BOOL; resolves CVehicle, comp 0x12 (0x1450572a0) reads active byte +0xac beside +0xa4 level and +0xa8 capacity (_HAS_NITROUS). Script 0x5CBDA7AE checks _HAS_NITROUS && !this. Clean window IS_HELI_PART_BROKEN..IS_PED_ARMED."
}
```
