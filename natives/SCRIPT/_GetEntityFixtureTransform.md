---
ns: SCRIPT
aliases: ["_GET_BUSINESS_FIXTURE"]
confidence: rage.tools iter2-medium
---
## _GET_ENTITY_FIXTURE_TRANSFORM

```c
// 0x969E32AABA75C352
BOOL _GET_ENTITY_FIXTURE_TRANSFORM(Hash p0, int p1, int p2, Entity p3, Any* p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x04468E40",
 "calls": 24,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Robbery fixture lookup (site,kind,index,entity) 1417ac690, writer 1417ac6d0 fills pos/rot/model at out+8 (as _TARGET_REGISTER_ENTITY_ROBBERY_FIXTURE); scripts loop j<_GET_ENTITY_FIXTURE_TYPE_COUNT and test DOES_OBJECT_OF_TYPE_EXIST_AT_COORDS(out.f_8,..,f_20)."
}
```
