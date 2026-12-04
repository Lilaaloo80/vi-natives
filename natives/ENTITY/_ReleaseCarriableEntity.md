---
ns: ENTITY
aliases: ["_RELEASE_TRACKED_ENTITY", "_RELEASE_SCRIPT_ENTITY_REF"]
confidence: rage.tools iter1-high
---
## _RELEASE_CARRIABLE_ENTITY

```c
// 0xE7140EE413B80B9F
void _RELEASE_CARRIABLE_ENTITY(Any* p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C10880",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C10880->0x03C2A1F0: resolves *entity, creates/flags carriable comp 0x22 (+0x180 bit 14, clears bit 17; shared with DETACH_CARRIABLE_ENTITY), drops via pickup helper & sets object despawn timer; 11 calls incl worldevents. Sorts RELEASE_BINK..RELEASE_ENTITY."
}
```
