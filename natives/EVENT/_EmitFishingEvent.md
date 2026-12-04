---
ns: EVENT
aliases: ["_EMIT_EVENT_TO_ENTITY_LIST", "_EMIT_EVENT_WITH_HASH_LIST"]
confidence: rage.tools iter2-medium
---
## _EMIT_FISHING_EVENT

```c
// 0xB9045DB19E7155F4
void _EMIT_FISHING_EVENT(Hash p0, Any* p1, int p2, BOOL p3, Entity p4);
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
 "rva": "0x044BDE70",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Fixed-type wrapper of the event emitter 141ab0880 (generic form 0x17B3) with type 0x31FFE8BB = joaat(\"fishing\"); story000 sends it after a catch (weight /0.45359236 lb, species-caught count of 40) with an award-hash array. Sorts before _EMIT_GAME_FLOW_EVENT."
}
```
