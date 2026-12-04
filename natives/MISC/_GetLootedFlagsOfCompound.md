---
ns: MISC
aliases: ["_GET_LOCAL_TERRITORY_FLAG", "_GET_MASK_OF_COMPOUND_LOCATIONS"]
confidence: rage.tools iter2-medium
---
## _GET_LOOTED_FLAGS_OF_COMPOUND

```c
// 0x58257ED08C62A66A
int _GET_LOOTED_FLAGS_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B860",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Compound record (142ace480) byte +0x78, the byte 0xBC2126EC writes; scripts test bit = robbery safe index and, if set, mark the safe empty_safe and fire unlocksafe; kingpin clears bits 0/1 for stash props. Sorts _GET_LIST_ENTRY_OF_FACTION < x < _GET_MATCHING.."
}
```
