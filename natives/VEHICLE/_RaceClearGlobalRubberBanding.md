---
ns: VEHICLE
aliases: ["_CLEAR_SCRIPT_VEHICLE_AUDIO_OVERRIDE"]
confidence: rage.tools iter1-high
---
## _RACE_CLEAR_GLOBAL_RUBBER_BANDING

```c
// 0xFDDB022B453E91AD
void _RACE_CLEAR_GLOBAL_RUBBER_BANDING();
```

## Research
```json
{
 "rva": "0x04A8C830",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04A8C830(impl 0x4aa5700) clears global 0x14a4bbf88=0, 0x14a4bbf8c=-1.0f and walks 0x14a4b9c6c race rubber-banding table (stride 0x88, shared w/ _SET_RUBBER_BANDING_PARAMS & _IS_ROUTE_VEHICLE_GOING_WRONG_WAY) restoring each vehicle's +0x3e88 profile. RaceClear<Raise."
}
```
