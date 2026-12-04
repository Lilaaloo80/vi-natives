---
ns: VEHICLE
aliases: ["_IS_CAR_ENTRY_ENABLED"]
confidence: rage.tools estimate low
---
## _IS_CAR_FLAG_SET

```c
// 0x481800777FFB3580
BOOL _IS_CAR_FLAG_SET(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04502A70",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: byte +0x11 bit0 of parking/population component 0x30023 (same lookup as the parked bits); garage and spawn-group scripts filter vehicles by it. Meaning unknown, name kept generic. Window INSERT_PLAYER_CONTENT_HOLD..IS_CORE"
}
```
