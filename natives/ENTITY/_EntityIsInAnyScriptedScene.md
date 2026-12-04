---
ns: ENTITY
aliases: ["_EVALUATE_ENTITY_IS_IN_ANIM_SCENE"]
confidence: rage.tools estimate low
---
## _ENTITY_IS_IN_ANY_SCRIPTED_SCENE

```c
// 0x81BB2A5FADF18311
BOOL _ENTITY_IS_IN_ANY_SCRIPTED_SCENE(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C080D0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: copies the entity component's 0x40-byte handle list; true if a handle resolves to an object (lock array 14ab73240, as _FIND_SCENE_FOR_ENTITY) without flag 0x17, state +0x43c 6..9, pointing back at the entity. Tested beside IS_ENTITY_PLAYING_ANIM_SCENE."
}
```
