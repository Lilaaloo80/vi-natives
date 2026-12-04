---
ns: ANIMSCRIPT
aliases: ["_SET_ENTITY_COMPONENT_LEVEL_2", "_SET_ANIM_SCRIPT_YAW_LIMITS"]
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_SET_TWIST_LIMITS

```c
// 0x0FB59CA149FB9AD1
void _ANIMSCRIPT_SET_TWIST_LIMITS(Any* p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03182A20",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes two floats at +0xa4/+0xa8 of entity component 0x11 (third range slot of four). Last of the four before _ANIMSCRIPT_SET_VECTOR2_PARAMS (Twist < Vector2, Yaw would not be); axis noun guessed"
}
```
