---
ns: ENTITY
aliases: ["_GET_IS_CARRIABLE_BLOCKED"]
confidence: rage.tools estimate low
---
## _GET_IS_CARRIABLE_ENTITY_BLOCKED

```c
// 0x7F09F2655807E344
BOOL _GET_IS_CARRIABLE_ENTITY_BLOCKED(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0B120",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: carriable comp 0x21 flags +0x10: bit 22, or bit 23 when the BOOL is set. gamemodes treats the entity as carriable only when false, beside GET_CARRIABLE_ENTITY_STATE/_CARRY_TYPE; sorts _GET_IS_BIRD..._GET_IS_CARRYING_ENTITY."
}
```
