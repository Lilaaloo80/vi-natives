---
ns: PLAYER
aliases: ["_REQUEST_INTERACTION_ATTRIBUTE_FOR_GROUP"]
confidence: rage.tools estimate low
---
## _REMOVE_PLAYER_INTERACTION_CONTEXT

```c
// 0x19029EC4DFC9512D
void _REMOVE_PLAYER_INTERACTION_CONTEXT(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04505720",
 "calls": 15,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: remove twin of _ADD_INTERACTION_CONTEXT: same group resolve and context-table 0x148efdb40 check, queues {group,hash,1} on +0x7740; cleanup beside _REQUEST_INTERACTION_GROUP_SETTING. Noun shaped by RemovePlayerDiscoverable* < x."
}
```
