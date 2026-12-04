---
ns: MISC
aliases: ["_RESET_CONTENT_LOCATION"]
confidence: rage.tools iter2-medium
---
## _REQUEST_UPDATE_CONTENT_LOCATION

```c
// 0x817B0652BB38D9C2
void _REQUEST_UPDATE_CONTENT_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD6060",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Finds the content location by hash (table 0x149e25070) and queues it on the manager's 60-slot update ring (140314900(0x149e24fe0, loc, 0,0,0)), as _CLEAR_EXTRA_LOCATION_TAGS does without its +0x2c reset; introprison passes Hash(\"int_priso\")."
}
```
