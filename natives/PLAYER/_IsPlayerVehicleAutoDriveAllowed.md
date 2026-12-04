---
ns: PLAYER
aliases: ["_CAN_PLAYER_VEHICLE_FOLLOW_GPS_ROUTE"]
confidence: rage.tools estimate low
---
## _IS_PLAYER_VEHICLE_AUTO_DRIVE_ALLOWED

```c
// 0xEC17F3A2877D9F8F
BOOL _IS_PLAYER_VEHICLE_AUTO_DRIVE_ALLOWED();
```

## Return value

## Research
```json
{
 "rva": "0x044FCC90",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: local player's vehicle (+0x898) control task 0x224..0x226 vfunc +0x4B0; boats need a GPS route point, others player flags +0x3B58; script gates on !0xBD22 and speed>2 before behaviour override. Sorts > inferred _CHANGE_PED_SPECIAL_ABILITY_METER."
}
```
