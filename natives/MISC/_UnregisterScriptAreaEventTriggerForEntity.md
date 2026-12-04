---
ns: MISC
aliases: ["_REMOVE_TAGGED_AREA_ALLOWANCE_FOR_ENTITY", "_UNREGISTER_TAGGED_AREA_ENTITY_ALLOWANCE"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ENTITY

```c
// 0x7BC0BE6506CAE7AA
void _UNREGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ENTITY(Hash p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1AAC0",
 "calls": 182,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "143c1c1c0 resolves the entity, then system 0x9c removes the (requester, entity) listener: exact twin of _REGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ENTITY (0x73AF, same 14086xxxx container). Sorts last of the unregister trio, after 0x52A5"
}
```
