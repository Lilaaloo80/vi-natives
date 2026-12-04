---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _RECORD_INSTANCE_OUTCOME_BY_GUID

```c
// 0x0E0890576740DC77
void _RECORD_INSTANCE_OUTCOME_BY_GUID(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C920",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Guid -> content record (map 0x14a922c10); outcome 12/13/14 bumps per-type counters (map 0x14a922ee0), 142b26fe0 applies the type's outcome table (0x14a922ef8) and linked cooldowns, writes outcome to script record +0x4c. Twin of 0xB485 by guid."
}
```
