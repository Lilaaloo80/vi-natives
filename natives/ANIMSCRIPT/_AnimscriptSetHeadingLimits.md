---
ns: ANIMSCRIPT
aliases: ["_SET_ENTITY_COMPONENT_LEVEL_3", "_SET_ANIM_SCRIPT_PITCH_LIMITS"]
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_SET_HEADING_LIMITS

```c
// 0xC20A8681434F3F40
void _ANIMSCRIPT_SET_HEADING_LIMITS(Any* p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03182960",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes two floats at +0xb0/+0xb4 of entity component 0x11 (fourth 12-byte range slot of four set by 1E25/5320/0FB5). _ANIMSCRIPT_ prefix keeps the block between _ANIMSCRIPT_IS_PED_MALE and _ANIMSCRIPT_SET_VECTOR2_PARAMS; axis nouns guessed"
}
```
