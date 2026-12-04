---
ns: PED
aliases: ["_OVERRIDE_PED_SPEECH_FLAG_51"]
confidence: rage.tools estimate low
---
## _OVERRIDE_PED_CAN_WEAR_HELMET

```c
// 0x4B847FD75D0C01AA
void _OVERRIDE_PED_CAN_WEAR_HELMET(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF6FF0",
 "calls": 60,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: same component +0xe48 bit 51 = !toggle, the bit _TASK_PED_REMOVE_HELMET sets from its keep-off arg; dirtracer calls (player,0) beside _SET_PLAYER_CAN_PICKUP_HAT(false). Sorts after 0F03 twin."
}
```
