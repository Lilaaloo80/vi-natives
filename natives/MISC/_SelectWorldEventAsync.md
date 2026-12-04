---
ns: MISC
aliases: ["_SCHEDULE_ASYNC_REQUEST"]
confidence: rage.tools iter1-medium
---
## _SELECT_WORLD_EVENT_ASYNC

```c
// 0xDA34BB10F77B476C
Any _SELECT_WORLD_EVENT_ASYNC(int p0, Any p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A8DB90",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A8DB90 (3/1): resolves thread object 0x9a9b4636d190295c and queues 0x50-byte async task in ring buffer 0x14a922dc8 via 0x142b2fdf0. story000 awaits it to read WorldEventSelectionResult; fits window ROLL_UP_WINDOW..SET_AIRCRAFT_PILOT_SKILL_NOISE_SCALAR."
}
```
