---
ns: VEHICLE
aliases: ["_TRIGGER_VEHICLE_ACTION", "_USE_VEHICLE_INTERACTION"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_ACTION_STATE

```c
// 0x128FB78EEF05D67F
void _SET_VEHICLE_ACTION_STATE(Vehicle p0, int p1, int p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03826BA0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: same manager; slot 1 writes {actionIndex, stateIndex+base} to +0x810, slots 2/3 to +0x818/+0x820. gamemodes calls it with (veh, entry, (cur+1)%count, 1) when an action is selected, except engine (SET_VEHICLE_ENGINE_ON)."
}
```
