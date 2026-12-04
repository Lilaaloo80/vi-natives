---
ns: PLAYER
aliases: ["IS_PLAYER_BEING_ARRESTED_C7F3", "_IS_GAMEPLAY_PLAYER_IN_VEHICLE_STATE"]
confidence: rage.tools estimate low
---
## _IS_GAMEPLAY_VEHICLE_LOCOMOTION_STATE_ACTIVE

```c
// 0xC7F3EAEFAB7558ED
BOOL _IS_GAMEPLAY_VEHICLE_LOCOMOTION_STATE_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04502C20",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: same ped property 0xDD068F98 as 0x379D, true when 5 or 6; introprologue only calls it after GET_VEHICLE_PED_IS_USING returned a live vehicle. IsGameModeState..IsGroupJoint order."
}
```
