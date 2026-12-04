---
ns: STREAMING
aliases: ["PREFETCH_SRL"]
confidence: rage.tools estimate low
---
## _PREFETCH_STREAMING_ASSETS

```c
// 0xB2880CF59A968B44
void _PREFETCH_STREAMING_ASSETS(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04460BD0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: copies a script array of {16 bytes, int} into a heap list and passes it to 142b3baa0, which fills maps 147bd87e0/87f0 that 0x02D2 empties; empty array only reads flag 147bdb958. One shared.cs call; noun guessed."
}
```
