---
ns: OBJECT
aliases: ["_GET_ENTITY_HELD_BY_ENTITY"]
confidence: rage.tools iter2-medium
---
## _GET_FISHING_TACKLE_ENTITY

```c
// 0x516CCA3A3FB37DC3
Entity _GET_FISHING_TACKLE_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83230",
 "calls": 19,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "rod extension 0xF8C4FCF4 handle +0x48 -> object handle; _SET_ACTIVE_FISHING_LINE_TARGET uses the same +0x48 object as the line start bone; story000 reads GET_ENTITY_COORDS of it next to ADD_ROPE. Noun inferred"
}
```
