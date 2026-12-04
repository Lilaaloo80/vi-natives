---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_LOT_INDEX_OF_ESTATE

```c
// 0x89DBDF4C7826D5EE
int _GET_LOT_INDEX_OF_ESTATE(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0445E2F0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: estate (0 = every owned estate) -> u16 lot index, 0xFF if none: 142b21da0 walks the estate's 0x40-stride lots (+0x50/+0x58, flags +0x2C bit0/bit1, the records _GET_REAL_ESTATE_LOTS shows). Story script tests byte > 0"
}
```
