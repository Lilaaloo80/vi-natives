---
ns: GRAPHICS
aliases: ["_IS_CORE_STATE_ACTIVE"]
confidence: rage.tools estimate low
---
## _IS_CUSTOM_LIGHTS_ACTIVE

```c
// 0xF43518F1377A2AB1
BOOL _IS_CUSTOM_LIGHTS_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04502AD0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns state dword of light manager 0x14a02d000 == 2 (manager of _SET_CUSTOM_LIGHTS_ENABLED, managed/movable lights); photo mode calls _DEACTIVATE_MOVABLE_LIGHTS when true. Order IS_CAR_FLAG_SET..IS_CUSTOM_LOCOMOTION_STATE_ACTIVE"
}
```
