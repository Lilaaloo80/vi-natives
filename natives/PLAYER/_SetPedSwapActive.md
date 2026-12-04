---
ns: PLAYER
aliases: ["_SET_PED_KNOCKOUT_SEQUENCE_ACTIVE", "_SET_PED_SWITCH_IN_PROGRESS"]
confidence: rage.tools estimate low
---
## _SET_PED_SWAP_ACTIVE

```c
// 0xA57D0A7C46C570F5
void _SET_PED_SWAP_ACTIVE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E90E40",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores the bool in byte 0x1498f84a8, returned by getter DDDB; helicopterhunt sets 1 right after _CHANGE_PLAYER_TO_PED to a tagged ped and claiming the perschar, 0 when the swap ends. Window SET_MISSION_FLAG..SET_PERSCHAR_DIRT."
}
```
