---
ns: MISC
aliases: ["_0x76FFD428E41FDC9E"]
confidence: rage.tools iter1-medium
---
## _SET_INSTANCE_OPTION_FLAG

```c
// 0x76FFD428E41FDC9E
void _SET_INSTANCE_OPTION_FLAG(int handle, BOOL toggle);
```

## Parameters
* **handle**:
* **toggle**:

## Research
```json
{
 "rva": "0x04A8FF20",
 "calls": 0,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A8FF20 (2/0): passes (int handle, args[1]!=0) to 0x144aa1b00 (between _ATTRIBUTE impl 0x4aa1b40 and _PARENT impl 0x4aa1ad0), validating handle in pool 0x14a922ec8 and writing bool to record+0x53. Fits _SET_INSTANCE_* cluster inside SET_HELI..SET_MISSION."
}
```
