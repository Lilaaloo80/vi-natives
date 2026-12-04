---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _SET_AREA_DATA_HASH

```c
// 0xAF1936091C11044F
BOOL _SET_AREA_DATA_HASH(int area, Hash key, Hash value);
```

## Parameters
* **area**:
* **key**:
* **value**:

## Return value

## Research
```json
{
 "rva": "0x03C1A550",
 "calls": 89,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "143c1d280: same key/value area extension (143c1d200) as _SET_AREA_DATA_BOOL/_INT, inserts a value of its own type; scripts call it next to _SET_AREA_DATA_INT/_BOOL on a new area with hash values."
}
```
