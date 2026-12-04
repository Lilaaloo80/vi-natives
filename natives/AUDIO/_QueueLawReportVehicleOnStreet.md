---
ns: AUDIO
aliases: ["_QUEUE_LAW_REPORT_VEHICLE_STREET"]
confidence: rage.tools iter1-medium
---
## _QUEUE_LAW_REPORT_VEHICLE_ON_STREET

```c
// 0x45C3A922203A309E
BOOL _QUEUE_LAW_REPORT_VEHICLE_ON_STREET(Vehicle p0, Ped p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BF78C0",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "0x04BF78C0/0x04C04F30 (5/1): builds vehicle description (0x14037d980/0x14037e810) and street report (0x14246b090, checks joaat(\"street\") 0x6AA75EC3) into law-report queue 0x140365c60; shared.cs passes GET_STREET_NAME_AT_COORD; not PREPARE_SOUND_WITH_ENTITY."
}
```
