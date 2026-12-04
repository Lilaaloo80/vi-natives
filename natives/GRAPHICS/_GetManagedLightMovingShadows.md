---
ns: GRAPHICS
aliases: ["_GET_MOVABLE_LIGHT_IS_ON", "_GET_MANAGED_LIGHT_LINKED_TO_PLAYER"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_MOVING_SHADOWS

```c
// 0xC9FF06A12F33D1D1
BOOL _GET_MANAGED_LIGHT_MOVING_SHADOWS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500200",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Light record byte +0x41, the field _SET_LIGHT_MOVING_SHADOWS writes (dirty +0x81); gamemodes combines it with +0x42 (shadows) into a none/static/moving option. Sorts FALLOFF < x < POSITION."
}
```
