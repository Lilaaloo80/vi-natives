---
ns: MISC
confidence: rage.tools iter2-medium
---
## _GET_ALL_ESTATES

```c
// 0xB735284B7A23BA3C
Any _GET_ALL_ESTATES(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0445DA50",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Walks the whole estate definition table 147bd5be8 (the _GET_REAL_ESTATE_HASHES table), keeps entries passing the kind&0x1F filter 1414d9d80, returns a hash array; scripts call (0,0) and iterate. Sorts before DD2D in the GetA.. run"
}
```
