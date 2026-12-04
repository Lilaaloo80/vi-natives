---
ns: ENTITY
aliases: ["SET_ENTITY_TRAFFICLIGHT_OVERRIDE", "_SET_TRAFFIC_INTERACTION_MODE"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_TRAFFIC_LIGHT_OVERRIDE

```c
// 0xB47B9FED1E77D95E
void _SET_TRAFFIC_LIGHT_OVERRIDE(Entity p0, int state);
```

## Parameters
* **p0**:
* **state**:

## Research
```json
{
 "rva": "0x03C16770",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "143c234b0 writes (state & 3) into bits 16-17 of entity +0xb0, a 0..3 state like GTA V SET_ENTITY_TRAFFICLIGHT_OVERRIDE (modpapi's guess); clubvideo sets 3 then 0 on a waypoint-playback vehicle; name sorts between SET_TRACKED_POINT_INFO and SET_TRANSITION_*"
}
```
