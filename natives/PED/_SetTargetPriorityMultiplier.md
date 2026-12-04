---
ns: PED
aliases: ["_SET_PED_VOICE_VOLUME"]
confidence: rage.tools iter1-medium
---
## _SET_TARGET_PRIORITY_MULTIPLIER

```c
// 0xDBD39D942FA529E0
void _SET_TARGET_PRIORITY_MULTIPLIER(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDBB00",
 "calls": 127,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BDBB00->0x04BDF2B0 gets/creates targeting comp 0x3B (shared with _SET_ENTITY_TARGETTABLE) and writes float +0xEC (not voice volume); scripts pass 2.0f/1.0f/0.75f beside SET_ENTITY_IS_TARGET_PRIORITY (41x) and _SET_ENTITY_THREAT_TIER (24x); fits SetTarget window. [RDR2 same native: _SET_PED_VOICE_VOLUME] [RDR2 same "
}
```
