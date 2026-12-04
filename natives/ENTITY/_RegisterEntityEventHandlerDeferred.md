---
ns: ENTITY
confidence: rage.tools iter2-medium
---
## _REGISTER_ENTITY_EVENT_HANDLER_DEFERRED

```c
// 0x47AD80BB81FD40B6
Entity _REGISTER_ENTITY_EVENT_HANDLER_DEFERRED(Entity p0, Hash p1, Any p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C10210",
 "calls": 720,
 "arg_cells": 4,
 "return_cells": 2,
 "evidence": "Entity event component, 1437d3ef0(comp,out,delegate,eventHash,list 2) returns 2-cell handle; unregister twin _UNREGISTER_ENTITY_EVENT_HANDLER_DEFERRED (list 2, same entity/hash in scripts); sorts before _REGISTER_ENTITY_EVENT_HANDLER (list 0)"
}
```
