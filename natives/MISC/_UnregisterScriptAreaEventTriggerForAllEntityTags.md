---
ns: MISC
aliases: ["_UNREGISTER_TAGGED_AREA_ALLOWANCES_FOR_GROUP"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ALL_ENTITY_TAGS

```c
// 0x3CC4845128E435CF
void _UNREGISTER_SCRIPT_AREA_EVENT_TRIGGER_FOR_ALL_ENTITY_TAGS(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C1AA20",
 "calls": 207,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "143c1c290: trigger system 0x9c, removes every entity-tag listener of the requester (the list 0x9347 _REGISTER_..._FOR_ENTITY_TAG fills, shared 14174b070); scripts pass GET_HASH_OF_THIS_SCRIPT_NAME after _CLEAR_SCRIPT_AREA_EVENT_TRIGGER"
}
```
