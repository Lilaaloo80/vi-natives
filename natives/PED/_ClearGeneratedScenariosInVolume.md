---
ns: PED
aliases: ["_ADD_SCENARIO_BLOCKING_VOLUME"]
confidence: rage.tools iter1-medium
---
## _CLEAR_GENERATED_SCENARIOS_IN_VOLUME

```c
// 0x1A24ECD6B3C636A5
int _CLEAR_GENERATED_SCENARIOS_IN_VOLUME(Volume p0, BOOL p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x0445CA30",
 "calls": 140,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x0445CA30->0x05B66760 resolves Volume, registers script resource type 0x2a with blockingFlags&0x3ff (same 10-bit mask as 0x0445C9E0) & returns handle validated by _IS_SCENARIO_BLOCKING_AREA_VALID. Renamed from non-official RDR3 _ADD_* to fit CLEAR_FOCUS..CLEAR_HD_AREA. [RDR2 same native: _ADD_SCENARIO_BLOCKING_VOLUME]"
}
```
