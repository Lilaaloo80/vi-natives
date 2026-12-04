---
ns: PLAYER
aliases: ["_GET_PROTAGONIST_MODE"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_RELATIONSHIP_TIER

```c
// 0x1042FF45EADB37E1
int _GET_RELATIONSHIP_TIER();
```

## Return value

## Research
```json
{
 "rva": "0x04501860",
 "calls": 110,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "same manager +0x194 clamped to 0/1/2 (0 when 0, 2 when >1); scripts map 0/1/else to \"Low\"/\"medium\"/high strings next to jason/lucia data"
}
```
