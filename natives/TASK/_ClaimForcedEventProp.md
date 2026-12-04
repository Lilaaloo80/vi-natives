---
ns: TASK
confidence: rage.tools estimate low
---
## _CLAIM_FORCED_EVENT_PROP

```c
// 0xC1C7C0904B53C419
void _CLAIM_FORCED_EVENT_PROP(Entity p0, Hash p1, Ped p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x0445C6E0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: looks the hash up in robbery-module map 14ab76a58 (0xf0 records) and adds entity component 0x39 holding {record, ped, int, entity} (0xa0 command for clones). introprologue: duffle bag item + player ped after TASK_CARRIABLE. Subblock boundary."
}
```
