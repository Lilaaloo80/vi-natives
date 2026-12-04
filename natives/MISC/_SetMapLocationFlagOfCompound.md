---
ns: MISC
aliases: ["_SET_LOCATION_FLAG_OF_COMPOUND"]
confidence: rage.tools estimate low
---
## _SET_MAP_LOCATION_FLAG_OF_COMPOUND

```c
// 0xA07CFB5742F38176
void _SET_MAP_LOCATION_FLAG_OF_COMPOUND(Hash p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C15880",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets/clears bit flag of the compound bitset +0x20 (+0x24 is _SET_ATTRIBUTE_FLAG_OF_COMPOUND); flags 1..5 also set a table-mapped state flag on the content location of the same hash. shared.cs sets flag 5 when progress >3."
}
```
