---
ns: STATS
aliases: ["_STAT_RECORD_MISSION_STOP"]
confidence: rage.tools iter1-medium
---
## _STAT_MISSION_STOP

```c
// 0x0A5431A08E00733E
void _STAT_MISSION_STOP();
```

## Research
```json
{
 "rva": "0x04464340",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04464340->0x0447c480 shares ICF-folded empty stats event poster (ctor 0x14332c820) with 0xDC31B251. Called in 0x0206057F/0xB63FE7D7 cleanup guarded by flag 0x800000/0x4000000 set after 0xDC31B251; sorts after _STAT_MISSION_START inside STAT_ID_SET_INT..SET_CHEAT."
}
```
