---
ns: ENTITY
aliases: ["_CLEAR_ENTITY_BLIP_LABEL", "_CLEAR_ENTITY_INTERACTION_LABEL"]
confidence: rage.tools iter2-medium
---
## _CLEAR_ENTITY_INTERACTION_CONTEXT

```c
// 0x90AC4FB7C2836E4D
void _CLEAR_ENTITY_INTERACTION_CONTEXT(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C06160",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Same +0x1e0 interaction record: int +0xb64 = 0, the hash _SET_ENTITY_INTERACTION_CONTEXT (0xDA24) stores (rob_bank etc.); robberbankjobintro clears it on a placed door entity next to rob_bank content slot. Twin of 0xDA24; was ..._LABEL."
}
```
