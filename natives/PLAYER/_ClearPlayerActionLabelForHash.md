---
ns: PLAYER
aliases: ["_CLOSE_PLAYER_ACTION", "_CLOSE_INTERACTION_CHOICE"]
confidence: rage.tools r1-high
---
## _CLEAR_PLAYER_ACTION_LABEL_FOR_HASH

```c
// 0xEB7B262E17C63AED
void _CLEAR_PLAYER_ACTION_LABEL_FOR_HASH(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD270",
 "calls": 17,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues a null-command removal of class 0xF318A98E, the IsA id of vtable 146625ae0 that _SET_PLAYER_ACTION_LABEL_FOR_HASH queues; scripts run it on every group option before _UNREGISTER_INTERACTION_GROUP."
}
```
