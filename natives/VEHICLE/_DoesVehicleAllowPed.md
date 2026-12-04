---
ns: VEHICLE
aliases: ["DOES_SCRIPTED_COVER_POINT_EXIST_AT_COORDS", "_IS_PED_ALLOWED_IN_VEHICLE"]
confidence: rage.tools iter1-medium
---
## _DOES_VEHICLE_ALLOW_PED

```c
// 0xAAE34B2F8AF34C8E
BOOL _DOES_VEHICLE_ALLOW_PED(Ped p0, Vehicle p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04BF3660",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "0x04BF3660/0x04C0C2E0 (6/1): resolves ped+veh and tests FUN_140c8dcd0 with 0x25C77B1E/0x9D9049B2 gated by bools; robbergetvehicle.cs reacts on false; sits right after DOES_PLAYER_VEH_HAVE_RADIO (DOES_* slot, not I)."
}
```
