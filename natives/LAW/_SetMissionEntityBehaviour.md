---
ns: LAW
aliases: ["_SET_PED_LAW_BEHAVIOUR", "_SET_MISSION_ENTITY_FLAGS"]
confidence: rage.tools iter1-medium
---
## _SET_MISSION_ENTITY_BEHAVIOUR

```c
// 0x0E8BD0B87E6522A1
void _SET_MISSION_ENTITY_BEHAVIOUR(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E90CC0",
 "calls": 33,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03E90CC0->0x03E95F80 resolves ped, ORs behaviourFlags into ped intelligence/law component +0x3c (0x145812650) and updates pooled bit 0x80 at 0x14ab72e08. 33 calls pass 1/2 on cop-faction peds. Not SET_MIN_TIME_BEFORE_HORSE_BUCKING. Window SET_MAX_WANTED_LEVEL..SET_MISSION_FLAG [RDR2 same native: _SET_PED_LAW_BEHAVIOU"
}
```
