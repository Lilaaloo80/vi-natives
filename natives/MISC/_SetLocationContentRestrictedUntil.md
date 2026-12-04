---
ns: MISC
aliases: ["_SET_LOCATION_HOSTILE_UNTIL"]
confidence: rage.tools estimate low
---
## _SET_LOCATION_CONTENT_RESTRICTED_UNTIL

```c
// 0x2FD5AD18F566B6A4
void _SET_LOCATION_CONTENT_RESTRICTED_UNTIL(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A903F0",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: timer map 147bd6130 key (location<<16|2<<8|byte), checked by 0x4CA9; getter 0x50C3 feeds content-location flag 17. story000 sets GET_GAME_TIMER()+20000 when a spawn point is visible, with 664F and F93F."
}
```
