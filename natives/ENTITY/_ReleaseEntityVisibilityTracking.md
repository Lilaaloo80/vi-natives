---
ns: ENTITY
aliases: ["_RELEASE_SCRIPT_ENTITY"]
confidence: rage.tools iter1-high
---
## _RELEASE_ENTITY_VISIBILITY_TRACKING

```c
// 0x1F0EAFD4F24BE2A6
void _RELEASE_ENTITY_VISIBILITY_TRACKING(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C108D0",
 "calls": 778,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C108D0->0x02083750: ResolveDynamicEntityRef then vfunc +0x1c8(ent, 0), exact inverse of ENTITY::_REQUEST_ENTITY_VISIBILITY_TRACKING (0x03C118D0->0x020836C0, +0x1c8(ent, 1)); 778 calls cleanup tracked arrays in coastguardraid. Not RELEASE_SCRIPT_GUID_FROM_ENTITY."
}
```
