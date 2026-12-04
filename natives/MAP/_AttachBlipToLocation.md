---
ns: MAP
aliases: ["_ATTACH_BLIP_TO_PLAYER_ACTION"]
confidence: rage.tools estimate low
---
## _ATTACH_BLIP_TO_LOCATION

```c
// 0xD53B89EF900F8F54
void _ATTACH_BLIP_TO_LOCATION(Hash p0, Blip p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044FCB50",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: local player waypoint component, record keyed by hash (same map the blip-waypoint path fills from _FIND_BLIP_LOCATION), appends blip to its int list if absent. Remove twin 0x6FB9; shared struct Method_6/7. Verb forced by Assisted..Block window."
}
```
