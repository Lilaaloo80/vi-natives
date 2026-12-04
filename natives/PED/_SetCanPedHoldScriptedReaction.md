---
ns: PED
aliases: ["_SET_CAN_PED_USE_GAME_OBJECT"]
confidence: rage.tools estimate low
---
## _SET_CAN_PED_HOLD_SCRIPTED_REACTION

```c
// 0xCFFBC2925714DF35
void _SET_CAN_PED_HOLD_SCRIPTED_REACTION(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8E920",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped comp +0x14 bit 11 set only while +0x13 bit 6 (reaction active), cleared on 0, notify 0x2b; _STOP_PED_SCRIPTED_REACTION clears the same bit. Script sets 1 after _START_PED_SCRIPTED_REACTION(player,1,5000), 0 after stop."
}
```
