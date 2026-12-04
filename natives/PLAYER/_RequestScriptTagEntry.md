---
ns: PLAYER
aliases: ["_REQUEST_SCENARIO_TYPE_GLOBALLY", "_REQUEST_TAG_ENTRY_FOR_PLAYER"]
confidence: rage.tools estimate low
---
## _REQUEST_SCRIPT_TAG_ENTRY

```c
// 0x27E79D1ED3E8D4CB
void _REQUEST_SCRIPT_TAG_ENTRY(Hash p0, Hash p1, int p2, BOOL p3, BOOL p4);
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
 "rva": "0x044611D0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: adds {requester,tag,value,b,b} to the current script thread's handler list (thread +0x378, as _REQUEST_SCENARIO_TYPE_FOR_PED), refreshing entities with that tag; no player. FOR_PLAYER broke ScriptSave<x<ScriptWithNameHashAsync."
}
```
