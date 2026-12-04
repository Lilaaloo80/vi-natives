---
ns: ENTITY
aliases: ["_BLOCK_ENTITY_CARRY_SLOT", "_BIND_CARRIABLE_ENTITY_TO_SOCKET"]
confidence: rage.tools iter2-medium
---
## _BLOCK_CARRIABLE_ATTACH_POINT

```c
// 0x33CEBBB25F6FBF3B
void _BLOCK_CARRIABLE_ATTACH_POINT(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C05D10",
 "calls": 50,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Writes the hash into a free one of 3 slots (+0x948/0x960/0x978) of carriable comp 0x21 (queued if missing); _UNSET_CARRIABLE_ATTACH_POINT zeroes it. billionaireconfront passes the hand NOT used by the following TASK_CARRIABLE, so it blocks that point."
}
```
