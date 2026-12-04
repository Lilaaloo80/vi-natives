---
ns: MISC
aliases: ["_GET_ALL_SCRIPT_AREA_INSTANCES"]
confidence: rage.tools estimate low
---
## _GET_ALL_LOCATION_ASSETS

```c
// 0x677D547AB69E8E97
Any* _GET_ALL_LOCATION_ASSETS();
```

## Return value

## Research
```json
{
 "rva": "0x03E84A40",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: walks map 0x1498f81f0 (0x50-byte entries, beside the TRY_GET_LOCATION_* maps 81e0/8200), filters and returns a script array of class 0x269040BC; shared.cs turns each element's GUID into an entity and matches it. Same map as 69BA."
}
```
