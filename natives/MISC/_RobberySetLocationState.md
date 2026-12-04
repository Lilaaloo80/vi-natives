---
ns: MISC
aliases: ["_SCENARIO_LOCATION_SET_FLAGS"]
confidence: rage.tools estimate low
---
## _ROBBERY_SET_LOCATION_STATE

```c
// 0x9A32FF9998EAE7BC
void _ROBBERY_SET_LOCATION_STATE(Hash p0, int p1, int p2, int p3, int p4, BOOL p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x04461440",
 "calls": 17,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: content location in state 3: sets bits 0x13/9/10/11 of +0x10, recomputes bit 7 from robbery-site counts (14ab76980, bank 0x3A15DB98) and notifies; robber scripts pass store hashes,1,0,0,0,0. _REVOKE_TAG_ENTRY_FOR_PLAYER<x<_ROPE_*."
}
```
