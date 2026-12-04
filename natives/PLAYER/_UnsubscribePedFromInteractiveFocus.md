---
ns: PLAYER
aliases: ["_UPDATE_PED_CARRY_STATE", "_UNSET_PED_AS_PLAYER_TARGET"]
confidence: rage.tools estimate low
---
## _UNSUBSCRIBE_PED_FROM_INTERACTIVE_FOCUS

```c
// 0xF707E2C0E9A5A84B
void _UNSUBSCRIBE_PED_FROM_INTERACTIVE_FOCUS(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450AAF0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: twin of 0x1FA5: finds the ped's record in DAT_1499aac20 and sets +0x25, walks vehicle occupants, clears bit 0x8 of its entry in player comp +0x10e0 (suspicion/target tracker); sniffer-dog script on the dog."
}
```
