---
ns: OBJECT
aliases: ["_GET_DEFAULT_DELAY_FOR_TYPE"]
confidence: rage.tools iter2-medium
---
## _GET_DEFAULT_DOOR_AUTOMATIC_DISTANCE

```c
// 0x874FA571DF2E3C4B
float _GET_DEFAULT_DOOR_AUTOMATIC_DISTANCE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1520",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "143ce2ce0 returns float table 0x1463409e0 for type 0..4 (3,1,3,3,3), else -1.0. criminalfail stores X(0)*2.2 and passes it to _SET_DOOR_AUTOMATIC_DISTANCE on two doors before _CLOSE_DOOR. Sorts _GET_DEEPLINK_ID < x < _GET_DESCRIPTOR_*."
}
```
