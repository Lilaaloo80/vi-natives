---
ns: ENTITY
aliases: ["_SET_AVOIDANCE_FLAGS_ON_ENTITY", "_SET_ALL_PED_BEHAVIOUR_FLAGS"]
confidence: rage.tools estimate low
---
## _SET_ALL_ENTITY_LOOT_FLAGS

```c
// 0x112DDA7969E67998
void _SET_ALL_ENTITY_LOOT_FLAGS(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C12310",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: dynamic entity; reads 23-bit word (comp 0x22 +0x160, default from config hash 0x3851EF1B) and writes flags&0x7FFFFF if changed. Bits gate the loot check of _SETUP_ENTITY_LOOT_CONFIG and CLEAR_AREA_OF_PEDS (bit 7). Third SET_ALL_*_FLAGS sibling."
}
```
