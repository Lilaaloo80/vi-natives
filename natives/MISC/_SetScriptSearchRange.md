---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_SCRIPT_SEARCH_RANGE

```c
// 0x4216A58F72734BD2
void _SET_SCRIPT_SEARCH_RANGE(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C16020",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf, global 0x146b531f4 = range*range (default 4.0, i.e. 2 m), read by one engine function; scripts pass 1.5 and 0.1. Subsystem unknown; noun a guess."
}
```
