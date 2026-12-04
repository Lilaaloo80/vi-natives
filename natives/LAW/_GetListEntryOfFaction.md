---
ns: LAW
aliases: ["_GET_LIST_ENTRY_OF_TERRITORY"]
confidence: rage.tools estimate low
---
## _GET_LIST_ENTRY_OF_FACTION

```c
// 0x6A19993CF58EAD74
BOOL _GET_LIST_ENTRY_OF_FACTION(Hash p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C0B800",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: faction record (142afa600) 28-byte list scanned for key, entry copied out, true if found; scripts substitute Hash(criminal) after LAW._IS_FACTION_OF_TYPE and pass the compound level key, reading six ints +4..+0x18. Sorts _GET_LINKED.. < x < _GET_LOOTED.."
}
```
