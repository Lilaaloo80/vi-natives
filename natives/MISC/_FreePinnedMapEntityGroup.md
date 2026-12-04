---
ns: MISC
aliases: ["FREE_MEMORY_FOR_LOW_QUALITY_PHOTO", "_FREE_MEMORY_FOR_PHOTO"]
confidence: rage.tools iter1-medium
---
## _FREE_PINNED_MAP_ENTITY_GROUP

```c
// 0x2FF1B85A20BAE9E1
void _FREE_PINNED_MAP_ENTITY_GROUP(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C089B0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C089B0->0x03c327f0 frees hash entries in map-entity group singleton 0x14ab730b8 (0x145854970/0x1425e2010/0x1425e20e0); exact cleanup pair of _PREPARE_MAP_ENTITY_GROUP (0x67F1) in 0x1B8BD131.cs type_F3A30BF4578D3AB8 (arcadegamehunter). Not photo; fits FREE_MEMORY..FREEZE."
}
```
