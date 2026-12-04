---
ns: PATH
aliases: ["_STOP_RECORD_AFTER_TIME"]
confidence: rage.tools iter2-medium
---
## _STOP_ROAD_TRAFFIC_AT_JUNCTION_FOR_TIME

```c
// 0x376812AF05A97A81
BOOL _STOP_ROAD_TRAFFIC_AT_JUNCTION_FOR_TIME(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04464EB0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Junction record by id: +0xc30=1,+0xc33=1,+0xc38 ms,+0xc3c now; light update then sets +0xc48=0x101 (all-red byte the green test reads, plus c49) after resetting the phase; robbergetvehicle passes 20000; window StopPlayerSwitch..StopStat"
}
```
