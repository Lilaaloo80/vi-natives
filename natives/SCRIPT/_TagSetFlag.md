---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _TAG_SET_FLAG

```c
// 0x86F40BC640AB7F07
void _TAG_SET_FLAG(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04468420",
 "calls": 378,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: 141e0b530(registry, tag, current script, 6, bool) sets/clears flag 6 of the (tag, script) record (the only other caller uses flag 2). Scripts set 1 right before _TAG_DELETE and 0 in spawn callbacks. Which flag 6 is remains unknown."
}
```
