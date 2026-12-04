---
ns: ANIMSCRIPT
aliases: ["_SET_ENTITY_COMPONENT_LEVEL_1", "_SET_ANIM_SCRIPT_ROLL_LIMITS"]
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_SET_PITCH_LIMITS

```c
// 0x532057B50B55360F
void _ANIMSCRIPT_SET_PITCH_LIMITS(Any* p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x031829A0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes two floats at +0x98/+0x9c of entity component 0x11 (second range slot of four, siblings C20A/1E25/0FB5). Sorted between HEADING and ROLL, below _ANIMSCRIPT_SET_VECTOR2_PARAMS; axis noun guessed"
}
```
