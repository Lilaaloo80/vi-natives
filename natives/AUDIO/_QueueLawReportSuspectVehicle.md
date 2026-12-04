---
ns: AUDIO
aliases: ["_QUEUE_LAW_REPORT_STOLEN_VEHICLE"]
confidence: rage.tools estimate low
---
## _QUEUE_LAW_REPORT_SUSPECT_VEHICLE

```c
// 0x3020D780C1CFFDD7
BOOL _QUEUE_LAW_REPORT_SUSPECT_VEHICLE(Vehicle p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF7830",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: vehicle description (14037d980/14037e810, as _QUEUE_LAW_REPORT_VEHICLE_ON_STREET) plus ped -> report 142466d50 -> law-report queue 140365c60; robbergetvehicle passes GET_VEHICLE_PED_IS_USING(ped); _PED < x < _VEHICLE_ON_STREET"
}
```
