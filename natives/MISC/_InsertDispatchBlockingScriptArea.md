---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _INSERT_DISPATCH_BLOCKING_SCRIPT_AREA

```c
// 0x428C3B6501DBFE54
int _INSERT_DISPATCH_BLOCKING_SCRIPT_AREA(int area);
```

## Parameters
* **area**:

## Return value

## Research
```json
{
 "rva": "0x03E82680",
 "calls": 24,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(script area) -> int: resolves the area (0x1413975d0, the script area resolver), takes the first free of 16 0x20-byte slots at 0x1498f8290 (dispatch blocking store, as _INSERT_DISPATCH_BLOCKING_SPHERE) and returns its index or -1; scripts pass _TAG_GET_AREA"
}
```
