---
ns: AUDIO
aliases: ["_QUEUE_LAW_REPORT_GUNSHOTS_AT_COORD"]
confidence: rage.tools estimate low
---
## _QUEUE_LAW_REPORT_LOCATION

```c
// 0x6BB578E4FC89D874
BOOL _QUEUE_LAW_REPORT_LOCATION(Vector3 p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF7750",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: refuses zero coords, builds a coords-only report (14246bf40, kind 0x120) and queues it on the law-report queue 140365c60; scripts pass the player's coords right after LAW.REPORT_CRIME; sorts between 0xD9C0 and _QUEUE_LAW_REPORT_PED"
}
```
