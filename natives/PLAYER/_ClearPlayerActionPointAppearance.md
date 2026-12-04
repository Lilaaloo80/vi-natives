---
ns: PLAYER
aliases: ["_DEACTIVATE_INTERACTION_GROUP", "_CLOSE_INTERACTION_GROUP"]
confidence: rage.tools r1-medium
---
## _CLEAR_PLAYER_ACTION_POINT_APPEARANCE

```c
// 0xF93FE5615A3D1926
void _CLEAR_PLAYER_ACTION_POINT_APPEARANCE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD2C0",
 "calls": 125,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues clear (payload 0, flag 1) of class 0x13BA15E8 on group queue +0x7430; disasm: vtable 146625cc0 that _SET_PLAYER_ACTION_POINT_APPEARANCE queues tests id 0x13BA15E8. Mirrored clear run Icon<LabelForHash<Point*<Prompt*. Was _CLOSE_INTERACTION_GROUP."
}
```
