---
ns: MISC
aliases: ["GET_FORMATION_POSITION_FOR_LEADER", "_GET_GLOBAL_SETTINGS_ENTRY_GUID_ARRAY"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_GUID_ARRAY

```c
// 0x2785B3FB4295D0FA
Entity _GET_GLOBAL_SETTINGS_INSTANCE_ATTRIBUTE_GUID_ARRAY(int p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044FF2B0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: *0x149e25720+0x180 store, array table +0x140 bsearched by attribute then key (loc<<32|idx), returns {ptr,count,stride 0x10}; script class keyed (loc,i) copies to Guid[]. Array twin of _TRY_GET_INSTANCE_ATTRIBUTE_GUID; prefix kept for rva order"
}
```
