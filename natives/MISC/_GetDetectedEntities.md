---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_DETECTED_ENTITIES

```c
// 0xAB0C12C0A0139DE5
int _GET_DETECTED_ENTITIES(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD1620",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 2/1: walks a fixed slot table (1492e2900, 16-byte {ptr,handle}) of pool handles, keeps those 143b2a720(entity, filter) accepts, copies them to the script array and returns the count; gamemodes calls it with p0.f_58 after volume checks."
}
```
