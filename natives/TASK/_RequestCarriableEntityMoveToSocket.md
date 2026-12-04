---
ns: TASK
aliases: ["_REQUEST_PED_CARRY_ENTITY", "_REQUEST_CARRIED_ENTITY_SLOT"]
confidence: rage.tools iter2-medium
---
## _REQUEST_CARRIABLE_ENTITY_MOVE_TO_SOCKET

```c
// 0x7732FA1794976637
void _REQUEST_CARRIABLE_ENTITY_MOVE_TO_SOCKET(Ped p0, Entity p1, Hash p2, int p3, BOOL p4);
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
 "rva": "0x044C2340",
 "calls": 60,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "Ped (type 3) + carriable entity (+0xEC flag 0x100): finds the ped's carry task 0x12A entry for it and calls the slot routine with the hash; scripts pass human_left_hand/human_duffle_back beside _BIND_CARRIABLE_ENTITY_TO_SOCKET. > _REQUEST_CARRIABLE_CONFIG."
}
```
