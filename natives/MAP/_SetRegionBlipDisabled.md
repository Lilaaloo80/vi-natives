---
ns: MAP
aliases: ["_CLEAR_BLIPS_FOR_REGION"]
confidence: rage.tools iter2-medium
---
## _SET_REGION_BLIP_DISABLED

```c
// 0x5B5F6F49EEC1A08B
void _SET_REGION_BLIP_DISABLED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BCFB0",
 "calls": 34,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Erases the id from the region-blip map (+0xa8/+0xb0) that MAP_ENABLE_REGION_BLIP fills; B63FE7D7 adds ids via MAP_ENABLE_REGION_BLIP(id,color_objective) and removes each with this. Verb fixed by window SET_ENTITIES_IN_AREA_RESET..STOP_*"
}
```
