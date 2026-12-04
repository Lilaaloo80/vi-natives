---
ns: VEHICLE
aliases: ["_SET_SCRIPT_VEHICLE_AUDIO_OVERRIDE"]
confidence: rage.tools iter1-high
---
## _RACE_SET_GLOBAL_RUBBER_BANDING

```c
// 0xF79B7B595908D70B
void _RACE_SET_GLOBAL_RUBBER_BANDING(float p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C870",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A8C870(impl 0x4aa56f0) sets 0x14a4bbf88=1, 0x14a4bbf8c=p1, 0x14a4bbf90=p0, walks 0x14a4b9c6c race rubber-banding table (shared w/ _SET_RUBBER_BANDING_PARAMS) updating route trackers (0x142e133b0) and applying profile 5; paired w/ 0xFDDB in 0x9EDAAB12.cs."
}
```
