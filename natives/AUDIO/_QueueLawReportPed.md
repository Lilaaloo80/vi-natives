---
ns: AUDIO
confidence: rage.tools iter1-medium
---
## _QUEUE_LAW_REPORT_PED

```c
// 0x30378601D0006082
BOOL _QUEUE_LAW_REPORT_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF77B0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04BF77B0/0x04C05220 (3/1): resolves ped, builds suspect report via 0x14246a560 or inline 0x144fd5630/0x145c442b0 and pushes to law-report queue 0x140365c60; called in brokendowncarwanted.cs and robbergetvehicle.cs crime switches; not PREPARE_SOUND."
}
```
