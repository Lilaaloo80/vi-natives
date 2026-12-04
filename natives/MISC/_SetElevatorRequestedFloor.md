---
ns: MISC
aliases: ["_SET_ELEVATOR_START_FLOOR"]
confidence: rage.tools estimate low
---
## _SET_ELEVATOR_REQUESTED_FLOOR

```c
// 0x634D7D8354291CC0
void _SET_ELEVATOR_REQUESTED_FLOOR(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1A6C0",
 "calls": 44,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: sets int +4 of the elevator override record (-1 none; entry kept while !=-1). Engine 1451fbde0/14536ac40 treat it as a pending call at that floor. Scripts pass -1 to clear, 0, 6. Sorts between the other _SET_ELEVATOR_* setters."
}
```
