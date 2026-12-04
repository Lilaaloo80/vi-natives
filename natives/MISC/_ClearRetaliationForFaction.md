---
ns: MISC
aliases: ["_CLEAR_FACTION_RETALIATION"]
confidence: rage.tools iter1-medium
---
## _CLEAR_RETALIATION_FOR_FACTION

```c
// 0x22F9E65651D3EEE8
void _CLEAR_RETALIATION_FOR_FACTION(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C064D0",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C064D0->0x03c36020 zeroes +4/+8/+0xc of faction record (shared w/ _SET_FOUND_FACTION_TIME_CLEARED) and posts event 0x228(1,faction,0); drivebyplayer/hopoutambush pass Hash(\"san4san\"). Not CLEAR_POPSCHEDULE_OVERRIDE_VEHICLE_MODEL; fits CLEAR_ENTITY..CLEAR_TIMECYCLE win."
}
```
