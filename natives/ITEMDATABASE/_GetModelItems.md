---
ns: ITEMDATABASE
confidence: rage.tools estimate low
---
## _GET_MODEL_ITEMS

```c
// 0x0681EF3CF8D7BDD6
void _GET_MODEL_ITEMS(Any p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A84670",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: same model table 14a922f30; record +0x38 list, de-duplicated item keys +0x20 into a script array that callers foreach and test with 0x6926DC25 (mod item for chassis slot). Sorts after _GET_MODEL_ITEM_KEYS."
}
```
