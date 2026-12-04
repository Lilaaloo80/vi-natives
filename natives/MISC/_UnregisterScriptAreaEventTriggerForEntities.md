---
ns: MISC
aliases: ["_UNREGISTER_TAGGED_AREA_ALLOWANCES_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ENTITIES

```c
// 0x52A5345C81531C7F
void _UNREGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ENTITIES(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C1AA70",
 "calls": 323,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "143c1c240: trigger system 0x9c, removes every entity listener of the requester from the 0x73AF (_REGISTER_..._FOR_ENTITY) container (shared 14118eaf0/140865fa0 with 0x7BC0); 301 of 323 calls pass GET_HASH_OF_THIS_SCRIPT_NAME at cleanup"
}
```
