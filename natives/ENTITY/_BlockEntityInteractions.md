---
ns: ENTITY
aliases: ["_BLOCK_FRAGMENT_BREAKING"]
confidence: rage.tools estimate low
---
## _BLOCK_ENTITY_INTERACTIONS

```c
// 0x0BB4E5BDAF5B995F
void _BLOCK_ENTITY_INTERACTIONS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C05DD0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes global byte 148d3be60; 140d0eaa0 returns !byte && enabled, gating 140d0e8b0, a per-entity candidate check (types 2-4, carriable comp flags). Arcade minigame task sets 1 on enter, 0 on exit. Noun a guess."
}
```
