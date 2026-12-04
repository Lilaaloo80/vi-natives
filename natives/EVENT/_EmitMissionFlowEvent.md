---
ns: EVENT
aliases: ["_FIRE_SCRIPT_WORLD_EVENT", "_EMIT_EVENT_WITH_PARAMS_C"]
confidence: rage.tools estimate low
---
## _EMIT_MISSION_FLOW_EVENT

```c
// 0xE16D7CEF323886E4
void _EMIT_MISSION_FLOW_EVENT(Hash p0, int p1, Hash p2, int p3, Entity p4);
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
 "rva": "0x044BDFC0",
 "calls": 10180,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: builder 14262c320, message decodes to \"FLOW_EVENT\"; ~8000 script calls pass (event, -1, Hash(\"engaged\"/\"exhausted\"), int, _GET_SCRIPT_THREAD_GUID). Order forces a noun between INVENTORY and PROGRESS; MISSION is a guess."
}
```
