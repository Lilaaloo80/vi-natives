---
ns: MISC
aliases: ["_TRACK_ROUTE_IS_LOOPED"]
confidence: rage.tools exe-ghidra-medium
---
## _TRACK_GET_IS_LOOPED

```c
// 0xC678A20EF67E4205
BOOL _TRACK_GET_IS_LOOPED(int track);
```

## Parameters
* **track**:

## Return value

## Research
```json
{
 "rva": "0x04A96090",
 "calls": 44,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Finds the track record in the map _TRACK_GET_NUM_ROUTES uses and returns byte +0x50; the racing script wraps a negative checkpoint index to the end only when it is true."
}
```
