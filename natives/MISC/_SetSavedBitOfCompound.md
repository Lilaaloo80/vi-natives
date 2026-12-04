---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_SAVED_BIT_OF_COMPOUND

```c
// 0x1BBEB270B8C1C77B
void _SET_SAVED_BIT_OF_COMPOUND(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15DD0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: compound record bitset +0x60 |= 1<<bit; shared calls it when index >= 0, else 0x3DC7(c,1) to set all. Sorts after _SET_ROUTE_IN_GPS_SLOT_ENABLED; noun a guess."
}
```
