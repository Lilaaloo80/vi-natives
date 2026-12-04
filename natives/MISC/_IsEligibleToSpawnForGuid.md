---
ns: MISC
aliases: ["_IS_ENTITY_ALLOWED_BY_GUID", "_IS_ENABLED_FOR_GUID"]
confidence: rage.tools iter2-medium
---
## _IS_ELIGIBLE_TO_SPAWN_FOR_GUID

```c
// 0x4CA90C91B5999C20
BOOL _IS_ELIGIBLE_TO_SPAWN_FOR_GUID(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A88C50",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "GUID record in map 14a922c08: true when no live instance holds the GUID (map 14a922d08) and its location (+0x64, bytes +0x68/+0x69) has no active restriction set by 0xF93F/0x664F/0x2FD5. Callers then start a new GUID instance."
}
```
