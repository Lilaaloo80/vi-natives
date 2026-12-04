---
ns: ENTITY
aliases: ["_ADD_ENTITY_TO_ENTITY_IGNORE_LIST", "_ADD_ENTITY_TO_ANOTHER_ENTITY_TRACKING_TRAILS"]
confidence: rage.tools iter2-medium
---
## _ADD_ENTITY_TO_CARRIABLE_ENTITY_LIST

```c
// 0xE949D65FD9A8E239
void _ADD_ENTITY_TO_CARRIABLE_ENTITY_LIST(Entity p0, Entity p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C04700",
 "calls": 12,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Add twin of _REMOVE_ENTITY_FROM_CARRIABLE_ENTITY_LIST: same (carrier, entity) resolve; adds comp 0x24 if missing and registers entity in its 0x90-stride list. Scripts pass vehicle + cargo item. Sorts _ADD_ENTITY_TAG < x < _ADD_ENTITY_TO_ENTITY_MASK."
}
```
