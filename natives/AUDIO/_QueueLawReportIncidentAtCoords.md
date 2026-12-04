---
ns: AUDIO
aliases: ["_QUEUE_LAW_REPORT_DISTURBANCE_AT_COORD"]
confidence: rage.tools estimate low
---
## _QUEUE_LAW_REPORT_INCIDENT_AT_COORDS

```c
// 0xD9C01B4B8F539DCA
BOOL _QUEUE_LAW_REPORT_INCIDENT_AT_COORDS(Ped p0, Vector3 p1, Hash p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04BF76B0",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "LOW: level 1..6 picks one of six report builders (142469470..830) from coords, crime hash (0xDF577BA5=crime_resist_arrest) and ped, queued on law-report queue 140365c60; scripts pass the wanted level; sorts _QUEUE_LAW_REPORT_CRIME < x"
}
```
