---
ns: LAW
aliases: ["_GET_KNOWN_PEDS_IN_RADIUS", "_GET_LAW_TARGETS_IN_SPHERE"]
confidence: rage.tools estimate low
---
## _GET_LAW_PEDS_IN_SPHERE

```c
// 0x8B9AAE89F3C6D24C
void _GET_LAW_PEDS_IN_SPHERE(Vector3 p0, float p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03E86580",
 "calls": 102,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: spatial query on ped tree 0x14ab72e08 with mask 0xc0/0x80 (bit 0x80 set by _SET_MISSION_ENTITY_BEHAVIOUR on cop peds), adds up to 32 peds to the itemset; scripts test size with wanted level; GetLawLastKnownCoords<X<GetLegacy."
}
```
