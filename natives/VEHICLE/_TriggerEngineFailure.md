---
ns: VEHICLE
aliases: ["TRACK_VEHICLE_VISIBILITY"]
confidence: rage.tools iter1-medium
---
## _TRIGGER_ENGINE_FAILURE

```c
// 0x868063AAEC38E430
void _TRIGGER_ENGINE_FAILURE(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A96330",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A96330->144a997a0 resolves Vehicle, sets sticky bit 15 (0x8000) of +0x10 on engine/keys comp (1450572a0) & fires notify 0xF; 0x90670B40 follows with SET_VEHICLE_ENGINE_ON(false), SET_VEHICLE_CAN_ENGINE_MISSFIRE(true), engine health check. Not TRACK_VEHICLE_VISIBILITY."
}
```
