---
ns: STATS
aliases: ["_STATS_DEACTIVATE_GAME_MODE"]
confidence: rage.tools exe-ghidra-medium
---
## _STAT_MODE_DEACTIVATE

```c
// 0x382F441F14BAC41F
void _STAT_MODE_DEACTIVATE(Hash gameMode);
```

## Parameters
* **gameMode**:

## Research
```json
{
 "rva": "0x04464890",
 "calls": 14,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(hash) -> same service sub-object as 0xA038, vfunc +0x20 (A038 uses +0x18); scripts call it with story000 when entering an arcade game and with the arcade mode hashes when leaving: the remove half of the pair"
}
```
