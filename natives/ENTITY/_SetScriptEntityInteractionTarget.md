---
ns: ENTITY
aliases: ["_SET_SCRIPT_ENTITY_ITEM_INFO", "_SET_SCRIPT_GAZE_TARGET"]
confidence: rage.tools iter1-medium
---
## _SET_SCRIPT_ENTITY_INTERACTION_TARGET

```c
// 0x8D895E22CC55EBB1
void _SET_SCRIPT_ENTITY_INTERACTION_TARGET(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15EC0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C15EC0->143c23f40 builds focus/target desc (145071840/145803ae0) from 64-byte struct targetData and writes/clears it on interaction comp 0x22 (140a0aa60/141bffd90+0xa94); shared.cs passes &local_50/ref local_78; sorts < SET_SCRIPT_GFX_DRAW_ORDER."
}
```
