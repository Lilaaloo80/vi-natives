---
ns: MISC
confidence: rage.tools iter2-stub
---
## _FORCE_ENTITY_COP_BLIP_SEARCH

```c
// 0xD7387DCE9FF752DA
void _FORCE_ENTITY_COP_BLIP_SEARCH(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E846E0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Empty body in retail (lock only). shared.cs calls (entity,1) for blip_style_cop entities in state 1, (entity,0) by default, paired with 1B2F for state 2. Sorts after 1B2F and before FORCE_LIGHTNING_FLASH."
}
```
