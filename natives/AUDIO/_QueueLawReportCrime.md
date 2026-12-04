---
ns: AUDIO
confidence: rage.tools iter1-medium
---
## _QUEUE_LAW_REPORT_CRIME

```c
// 0xE97A422A2EF46064
BOOL _QUEUE_LAW_REPORT_CRIME(Hash p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF7630",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04BF7630/0x04C056E0 (3/1): builds crime record (0x145834d60/0x145750f80), wraps as type-5 report (0x145b3b830), queues to law-report lock 0x14a9fbde8 via 0x140365c60; scripts pass crime_robbery/crime_theft_plane/crime_theft_vehicle; not PREPARE_SOUND."
}
```
