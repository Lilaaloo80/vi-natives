---
ns: CAMERA
aliases: ["_UNLOCK_PLAYER_TARGET_PED", "_UNDO_PED_LOCAL_PLAYER_LINK"]
confidence: rage.tools estimate low
---
## _UNFLAG_HEADSHOT_EXECUTE_SLOWCAM_PED

```c
// 0xC4988E95A49C8290
void _UNFLAG_HEADSHOT_EXECUTE_SLOWCAM_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD9A40",
 "calls": 42,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: removes ped id (+0x9c) from hash set +0x1790 (count +0x17a0) of the local player's +0x10c8 component under lock 0x1499aaa48: remove twin of 0x11C1. Scripts call it when resetting accuracy/flag 106. Window forces Und..Unl after _UNDO_ALL_PED_GROUP_LINKS."
}
```
