---
ns: MISC
aliases: ["_GET_UNITS_OF_TERRITORY"]
confidence: rage.tools estimate low
---
## _GET_UNITS_OF_COMPOUND

```c
// 0xAC82BA573EF4F584
Any _GET_UNITS_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0CA80",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: compound record (142afa5a0) array view {ptr +0xa0, count +0xa8, elem 0x10}; scripts match element +0 to a key and copy the 16-byte entry, iterating it when _IS_STATE_FLAG_OF_COMPOUND_SET(c,2|4) is false. Sorts _GET_TOTAL_OF.. < x < _GET_UNRESOLVED.."
}
```
