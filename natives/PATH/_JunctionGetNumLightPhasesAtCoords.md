---
ns: PATH
aliases: ["_JUNCTION_GET_LIGHT_STATE_AT_COORDS"]
confidence: rage.tools iter2-medium
---
## _JUNCTION_GET_NUM_LIGHT_PHASES_AT_COORDS

```c
// 0x1BB5DAAD21AA23D1
int _JUNCTION_GET_NUM_LIGHT_PHASES_AT_COORDS(Vector3 p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04469AF0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Nearest active junction within 50 m (144ed8850, 2500 squared) and returns +0x754, the phase count the light update loops over (0x758 + i*0x18 durations), else 0; backseatholdup tests > 0 near the player; sorts after _JUNCTION_GET_ENTRANCE_INFO"
}
```
