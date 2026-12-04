---
ns: EVENT
aliases: ["_EMIT_EVENT_TO_THREAD", "_EMIT_EVENT_WITH_PARAMS_B"]
confidence: rage.tools iter2-high
---
## _EMIT_INVENTORY_FLOW_EVENT

```c
// 0x55339FB1850FFF68
void _EMIT_INVENTORY_FLOW_EVENT(Hash p0, int p1, Hash p2, int p3, Entity p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x044BDF50",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Dispatcher 1444f6d10 with builder 140a28730: message vtable 1462045d0 whose name decodes to \"FLOW_INVENTORY\". shared.cs passes event 0xE9427E32 with an inventory item GUID from _INVENTORY_FIND_GUID_FROM_ITEMID."
}
```
