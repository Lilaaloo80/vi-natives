---
ns: PED
aliases: ["_SET_PED_LIMB_HEALTH"]
confidence: rage.tools iter2-medium
---
## _SET_PED_MAX_HEALTH_SEGMENT

```c
// 0x438EF01B6A17C8D7
void _SET_PED_MAX_HEALTH_SEGMENT(Ped p0, float p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BD97A0",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Finds entry 'segment' in the health set SET_PED_MAX_HEALTH uses (creating the comp if needed), sets its max, refreshes totals and fires callbacks; scripts call (ped,N,3) right before SET_PED_MAX_HEALTH(ped,N). Sibling of _SET_PED_HEALTH_SEGMENT_*."
}
```
