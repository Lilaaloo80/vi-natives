---
ns: VEHICLE
aliases: ["_SET_TRAILER_ATTACHED"]
confidence: rage.tools exe-ghidra-medium-official
---
## SET_TRAILER_LEGS_RAISED

```c
// 0x2CA2B25AA4F2F072
void SET_TRAILER_LEGS_RAISED(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A915B0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(vehicle): looks up a vehicle part by hash in the component map and calls its vfunc +0x50 with 1.0f (fully raised); robbergetvehicle calls it on the trailer right before ATTACH_VEHICLE_TO_TRAILER, duitractor likewise; official GTA V name fits window"
}
```
