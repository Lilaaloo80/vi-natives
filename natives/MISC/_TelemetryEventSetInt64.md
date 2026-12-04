---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TELEMETRY_EVENT_SET_INT64

```c
// 0xBA779A3EF147D6B7
void _TELEMETRY_EVENT_SET_INT64(int p0, int p1, Any p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044CACA0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Event field setter: descriptor stride 0x50 must have type byte 3 (else non-fatal error), writes 8 bytes; scripts pass a long (often a _TELEMETRY_CREATE_UNIQUE_ID value) to field 4; sits between EVENT_SET_ENTITY (type 9) and the type-2 setter"
}
```
