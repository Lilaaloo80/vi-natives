---
ns: PERSCHAR
aliases: ["GET_PLAYER_DISMOUNT_TIMESTAMP"]
confidence: rage.tools r1-high
---
## _GET_PLAYER_PERSCHAR_DIRT_INFO_FOR_ZONE

```c
// 0x7F8ADB0301DBABC2
BOOL _GET_PLAYER_PERSCHAR_DIRT_INFO_FOR_ZONE(Hash p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E86D40",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Impl fills perschar dirt records (1427c9060), bsearches key==zone, copies {level,timestamp,float,int}; scripts loop _GET_DIRT_ZONE_HASHES, test level>1 and age>90s before _DECREASE_PERSCHAR_DIRT_LEVELS. Not dismount; RDR2 name was community."
}
```
