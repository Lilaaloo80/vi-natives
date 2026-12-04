---
ns: EVENT
aliases: ["_FIRE_WORLD_EVENT", "_EMIT_EVENT_WITH_PARAMS_E"]
confidence: rage.tools iter2-high
---
## _EMIT_WORLD_FLOW_EVENT

```c
// 0xD4675837367FB7A5
void _EMIT_WORLD_FLOW_EVENT(Hash p0, int p1, Hash p2, int p3, Entity p4);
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
 "rva": "0x044BE0A0",
 "calls": 54,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Dispatcher 1444f6d10 with builder 140d8e2d0: message vtable 146204870 whose name decodes to \"FLOW_WORLD\". Used by worldevents.cs (0x8B9FBE4F, 1, Hash(\"available\"), ...), storyhubs and story modes."
}
```
