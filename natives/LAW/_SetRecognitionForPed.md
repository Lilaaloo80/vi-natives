---
ns: LAW
aliases: ["_TRIGGER_LAW_RESPONSE_FOR_PED_CRIMES"]
confidence: rage.tools iter2-medium
---
## _SET_RECOGNITION_FOR_PED

```c
// 0xA5A37B524A8B714E
void _SET_RECOGNITION_FOR_PED(Entity p0, Hash p1, Entity p2, BOOL p3, BOOL p4);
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
 "rva": "0x03C1B4C0",
 "calls": 5,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "Same law-record walk as 0x765E; per record 142aec7a0 sets +0xa8 if p3 and snapshots appearance (144fd5630, as _GET_RECOGNITION_STATE_FOR_PED_*) and vehicle colour/plate/dirt. clubmeet calls (player,law,player,1,1). Twin of 0x765E."
}
```
