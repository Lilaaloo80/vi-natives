---
ns: GRAPHICS
aliases: ["_SET_VISUAL_OVERRIDE_ON_ENTITY", "_SET_SCREEN_ENABLED_ON_ENTITY"]
confidence: rage.tools iter1-medium
---
## _SKIP_DEFAULT_RENDER_TARGET_ON_ENTITY

```c
// 0x86F7B27E53A30C34
void _SKIP_DEFAULT_RENDER_TARGET_ON_ENTITY(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16C50",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C16C50->143c23280 converts entity to pool id and under render-target lock 147663cc0 writes BOOL at +0x14 in table 147661280 (14260cc00); shared.cs sets 1 when showing UI app on entity and 0 on close; map-entity twin is 0xBF35; sorts < START_ENTITY_FIRE."
}
```
