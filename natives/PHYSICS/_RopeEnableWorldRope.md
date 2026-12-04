---
ns: PHYSICS
confidence: rage.tools iter2-medium
---
## _ROPE_ENABLE_WORLD_ROPE

```c
// 0x1B6671E00CA94D27
void _ROPE_ENABLE_WORLD_ROPE(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044616F0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(hash, bool): global rope manager *14ab6c900, 142e7cc60 finds the hash group and 142e7c050(rope,1,toggle) runs on each rope; twin of _ROPE_ENABLE_ENTITY_ROPE (entity manager); kolt stash house enables 0xF2FBC554/0x83F4BCD4"
}
```
