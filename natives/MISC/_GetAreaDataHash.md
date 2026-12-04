---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _GET_AREA_DATA_HASH

```c
// 0x81EB895A8F9063D0
BOOL _GET_AREA_DATA_HASH(int area, int key, Any* outValue);
```

## Parameters
* **area**:
* **key**:
* **outValue**:

## Return value

## Research
```json
{
 "rva": "0x03C192D0",
 "calls": 28,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Area key/value extension 0x9b (shared with _GET_AREA_DATA_BOOL/INT), value type 3 -> *out = 32-bit value; scripts compare the result with hashes/ids."
}
```
