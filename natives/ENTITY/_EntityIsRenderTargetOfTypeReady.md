---
ns: ENTITY
aliases: ["_ENTITY_HAS_TRACKED_RECORD", "_ENTITY_IS_IN_SCRIPTED_SCENE_OF_TYPE"]
confidence: rage.tools estimate low
---
## _ENTITY_IS_RENDER_TARGET_OF_TYPE_READY

```c
// 0xDFBDBA6EC647BCFA
BOOL _ENTITY_IS_RENDER_TARGET_OF_TYPE_READY(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C08130",
 "calls": 23,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: looks the entity key up in table 147661240 (render-target map of _REMOVE_RENDER_TARGET_FROM_ENTITY/_UPDATE_VISUAL_STATE_ON_ENTITY): true if record byte +0xc == type, state +0xd bit1 and int +8 != 0. Scripts poll (e,0). Not the anim-scene list of 81BB."
}
```
