---
ns: PERSCHAR
aliases: ["_DOES_PLAYER_DIRT_RECORD_EXIST"]
confidence: rage.tools estimate low
---
## _DOES_PERSCHAR_RECORD_HAVE_FLAG

```c
// 0xB92BEDE7C6CCDCA1
BOOL _DOES_PERSCHAR_RECORD_HAVE_FLAG(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E83E70",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: binary-searches the 0x948-byte perschar record table 0x1478ABA10 by hash and returns byte +0x40 (false if absent). One gamemodes call gates a variant pick (0x1465A09B) on it. Flag meaning unknown; sorts after 0x99AD, before _DOES_RAY_INTERSECT_SPHERE."
}
```
