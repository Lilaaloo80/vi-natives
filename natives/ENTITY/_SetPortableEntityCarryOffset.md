---
ns: ENTITY
aliases: ["_SET_PROP_CARRY_OFFSET"]
confidence: rage.tools estimate low
---
## _SET_PORTABLE_ENTITY_CARRY_OFFSET

```c
// 0x4A6560C618A11572
void _SET_PORTABLE_ENTITY_CARRY_OFFSET(Entity p0, Vector3 p1, BOOL p2, float p3, BOOL p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x03C15BF0",
 "calls": 1,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "LOW: portable comp 0x2f: stores vector at +0xb0 (z += float +0x11c when bool), float kept if >=0, last BOOL into bit 5 of +0x10 (CARRY_ENABLED's bit); queued if no comp. overpassidiots passes a global vector, 0, -1.0, 1."
}
```
