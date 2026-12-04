---
ns: VEHICLE
aliases: ["_SET_VEHICLE_FORCE_LOCKED"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_FOLLOWS_TRAFFIC_RULES

```c
// 0xE58DF7C6A242574A
void _SET_VEHICLE_FOLLOWS_TRAFFIC_RULES(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A93360",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: comp 14502b780 AI flags +0x254 bit 5, same dword as SET_VEHICLE_WILL_TELL_OTHERS_TO_HURRY (bit 15); showroomtrailercardeliver sets 1 on two tagged vehicles at a Chase phase; sorts SET_VEHICLE_FIXED..FORWARD_SPEED"
}
```
