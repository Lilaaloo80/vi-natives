---
ns: ENTITY
confidence: rage.tools exe-ghidra-medium
---
## _UNREGISTER_ENTITY_EVENT_HANDLER_DEFERRED

```c
// 0xE742272164C8B8F5
void _UNREGISTER_ENTITY_EVENT_HANDLER_DEFERRED(Entity p0, int p1, Entity p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C17B50",
 "calls": 395,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "143c21f10: entity's script event component, removes the handler for the event hash from list 2 (core shared with _UNREGISTER_ENTITY_EVENT_HANDLER); scripts call it as the counterpart of register 0x47AD80BB81FD40B6 with the same entity/hash"
}
```
