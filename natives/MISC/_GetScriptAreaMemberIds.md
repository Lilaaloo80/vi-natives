---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_SCRIPT_AREA_MEMBER_IDS

```c
// 0xB2F58CB4F6B65D3B
void _GET_SCRIPT_AREA_MEMBER_IDS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C19940",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: same record lookup as _HAS_MAP_STATE_PENDING_CHANGE (flag +0x61&2, ext 0x69), vfunc +0x28 collects up to 64 ints into a new script array. Only called from native.cs wrappers. Forced between GET_SCRIPT_AREA_LINKED_TO_MAP_STATE and _NAME_HASH"
}
```
