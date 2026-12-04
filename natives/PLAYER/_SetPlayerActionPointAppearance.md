---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_POINT_APPEARANCE

```c
// 0x476D759F624BD885
void _SET_PLAYER_ACTION_POINT_APPEARANCE(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507350",
 "calls": 1221,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on the interaction group (GET_PLAYER_GROUP resolver) a nonzero hash queues command 0x146625cc0; 1221 sites right after _REGISTER_INTERACTION_GROUP with Hash(\"Invisible\"), \"shopkeeper\", \"bartender\"; a group display style. POINT kept as 0x9D08's noun"
}
```
