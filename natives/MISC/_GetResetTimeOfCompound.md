---
ns: MISC
aliases: ["_GET_RESPAWN_TIME_OF_TERRITORY", "_GET_RESPAWN_TIME_OF_COMPOUND"]
confidence: rage.tools iter2-medium
---
## _GET_RESET_TIME_OF_COMPOUND

```c
// 0x8B8AE2175CD2651A
int _GET_RESET_TIME_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0C450",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Compound record int +0x1C, the field _SET_SCHEDULED_RESET_TIME_OF_COMPOUND writes; caller tests >0 and <= _GET_SECONDS_SINCE_BASE_YEAR. GET_SCHEDULED_ would break order (after GET_ROUTE_LENGTH), so RESET_TIME."
}
```
