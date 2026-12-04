---
ns: STATS
aliases: ["_STAT_RECORD_WORLD_EVENT_START"]
confidence: rage.tools iter1-medium
---
## _STAT_MISSION_START

```c
// 0xDC31B251A004317E
void _STAT_MISSION_START();
```

## Research
```json
{
 "rva": "0x04464300",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04464300->0x0447c480 posts empty stats event (ctor 0x14332c820) to pool 0x148568a78. Called in worldevents scripts 0x0206057F/0xB63FE7D7 before setting active flag 0x800000/0x4000000; paired with stop 0x0A5431A0 at 0x04464340. Renamed from WORLD_EVENT to sort before STOP."
}
```
