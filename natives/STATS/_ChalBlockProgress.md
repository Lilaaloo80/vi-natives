---
ns: STATS
confidence: rage.tools iter2-medium
---
## _CHAL_BLOCK_PROGRESS

```c
// 0x33451AC70E83BC37
void _CHAL_BLOCK_PROGRESS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CCDE30",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "143ceaa60 -> 142f63360 adds (true) or removes (false) the running thread id (+0x348) in list 0x147efccc0; 141fe8ef0 reports the list non-empty to skip an update. motelmontage sets 1/0 around the montage. Window CHAL_ADD..CHAL_IS_GOAL_ACTIVE."
}
```
