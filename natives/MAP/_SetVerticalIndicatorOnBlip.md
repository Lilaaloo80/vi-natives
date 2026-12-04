---
ns: MAP
aliases: ["_SET_TRACKED_POINT_ACTIVE"]
confidence: rage.tools estimate low
---
## _SET_VERTICAL_INDICATOR_ON_BLIP

```c
// 0xB4FE99E6417FB9C0
BOOL _SET_VERTICAL_INDICATOR_ON_BLIP(Blip p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C3F90",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: blip modifier byte +0x31 (+0x37 dirty) then refresh 140c1c360, like _SET_OBJECTIVE_BLIP_ACTIVE (+0x33). Set to 1 on an entity blip after _BLIP_SET_ATTACHED_ENTITY and SET_BLIP_SCALE. Window SET_TEXT_RENDER_ID..SET_WAYPOINT_OFF."
}
```
