---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _TELEMETRY_EVENT_DELETE

```c
// 0x92F2DD116F2B61B8
void _TELEMETRY_EVENT_DELETE(int eventId);
```

## Parameters
* **eventId**:

## Research
```json
{
 "rva": "0x044CABA0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "14194cf50 removes the instance from the map 0x4B19 fills, under the same lock; every call site zeroes the stored id afterwards"
}
```
