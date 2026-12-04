---
ns: EVENT
aliases: ["_EMIT_EVENT_TO_TARGET", "_EMIT_EVENT_WITH_PARAMS_A"]
confidence: rage.tools iter2-high
---
## _EMIT_GAME_FLOW_EVENT

```c
// 0x926CFE74D7BCB3C4
void _EMIT_GAME_FLOW_EVENT(Hash p0, int p1, Hash p2, int p3, Entity p4);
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
 "rva": "0x044BDEE0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "Dispatcher 1444f6d10 with builder 142632150: message vtable 146204480 whose name accessor decodes (XOR) to \"FLOW_GAME\"; -1 marks absent int fields, zero guid absent. Five emitters sort GAME<INVENTORY<?<PROGRESS<WORLD after _EMIT_EVENT_WITH_HASH_LIST."
}
```
