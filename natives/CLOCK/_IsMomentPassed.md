---
ns: CLOCK
confidence: rage.tools exe-ghidra-medium
---
## _IS_MOMENT_PASSED

```c
// 0xC2141194B0CD85A4
BOOL _IS_MOMENT_PASSED(int timestamp);
```

## Parameters
* **timestamp**:

## Return value

## Research
```json
{
 "rva": "0x03CD4500",
 "calls": 27,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Returns arg < _GET_SECONDS_SINCE_BASE_YEAR() (days*86400 + time of day of the game clock); scripts drop queued timed entries whose timestamp this reports as passed; exact word guessed"
}
```
