---
ns: CLOCK
confidence: rage.tools exe-ghidra-medium
---
## _SET_ENCODED_DATE_TIME

```c
// 0x484E801B01B4B2DF
void _SET_ENCODED_DATE_TIME(Any* outTime, int second, int minute, int hour, int day, int month, int year);
```

## Parameters
* **outTime**:
* **second**:
* **minute**:
* **hour**:
* **day**:
* **month**:
* **year**:

## Research
```json
{
 "rva": "0x03CD70B0",
 "calls": 207,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "builds a date (day, month, year) and time (hour, minute, second) and writes seconds since base year 1970 (0x7b2) to the ref; scripts pass GET_CLOCK_SECONDS..GET_CLOCK_YEAR then read _GET_HOURS_FROM_SECONDS of the result."
}
```
