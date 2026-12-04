---
ns: ANIMSCRIPT
aliases: ["_SET_ENTITY_COMPONENT_LEVEL_0", "_SET_ANIM_SCRIPT_TWIST_LIMITS"]
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_SET_ROLL_LIMITS

```c
// 0x1E250D26787BFAE6
void _ANIMSCRIPT_SET_ROLL_LIMITS(Any* p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x031829E0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes two floats at +0x8c/+0x90 of entity component 0x11 (first range slot of four, siblings C20A/5320/0FB5). Sorted after PITCH, below _ANIMSCRIPT_SET_VECTOR2_PARAMS; axis noun guessed"
}
```
