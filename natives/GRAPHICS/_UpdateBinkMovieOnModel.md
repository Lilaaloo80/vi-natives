---
ns: GRAPHICS
aliases: ["_UPDATE_MODEL_PALETTE_PRESET"]
confidence: rage.tools exe-ghidra-medium
---
## _UPDATE_BINK_MOVIE_ON_MODEL

```c
// 0x8355B9036B837360
BOOL _UPDATE_BINK_MOVIE_ON_MODEL(Hash modelHash, int slot, int binkMovie);
```

## Parameters
* **modelHash**:
* **slot**:
* **binkMovie**:

## Return value

## Research
```json
{
 "rva": "0x03C17F30",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "First arg is a 64-bit model hash (0xE0E79A942FE47901 in a switch over entityModel); converts arg3 via the bink handle table, -1 clears, writes a per-model store (1426175d0); model-wide twin of B385."
}
```
