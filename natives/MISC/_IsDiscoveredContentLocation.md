---
ns: MISC
aliases: ["_IS_CONTENT_LOCATION_ENABLED"]
confidence: rage.tools iter1-medium
---
## _IS_DISCOVERED_CONTENT_LOCATION

```c
// 0xABB2FEE2751F2952
BOOL _IS_DISCOVERED_CONTENT_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD3F80",
 "calls": 104,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03CD3F80->0x143ce1360 looks up locationHash in content-location table 0x149e25070 and returns bit 0 of +0x10; check-then-set pair (76x) with bit-0 setter 0x480014E54CD33903 at 0x03CD6C10 (before SET_DOOR_*) on motel/hangout hashes; fits IS_CONTENT_*..IS_DOOR_CLOSED."
}
```
