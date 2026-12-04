---
ns: MISC
aliases: ["_AMBIENT_FEATURE_ENABLE"]
confidence: rage.tools estimate low
---
## _ANNOUNCE_ACTIVITY_START

```c
// 0x652BC3636B839F7A
void _ANNOUNCE_ACTIVITY_START(BOOL p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044BCB90",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: same message pair as 0xA871 plus a UI-state counter bump and a flag for id 0x8D41E8EA; shared class calls it with its id (conveniencestore, pawnshop) on entry, then f_14=true. Start half; sorts after _ANNOUNCE_ACTIVITY_END."
}
```
