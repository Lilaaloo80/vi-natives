---
ns: MISC
aliases: ["_DELETE_SCRIPT_AREA"]
confidence: rage.tools exe-ghidra-medium
---
## _REMOVE_AREA

```c
// 0x375442F85CEAD890
int _REMOVE_AREA(int area);
```

## Parameters
* **area**:

## Return value

## Research
```json
{
 "rva": "0x03C1A390",
 "calls": 1160,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "141397590: gets the script area, detaches it, flags it for removal (+0x40 |= 0x10) and frees its linked handles; always returns 0; 1160 script calls, then the script zeroes its area handle. Named to sort between 0x5620 and _REMOVE_MAP_STATE_REQUEST."
}
```
