---
ns: STREAMING
aliases: ["_DEACTIVATE_GAMEMODE_CONTENT"]
confidence: rage.tools exe-ghidra-medium
---
## _UNLOAD_GAMEMODE_CONTENT

```c
// 0xB0584804833510A0
BOOL _UNLOAD_GAMEMODE_CONTENT(Hash pack, Hash item, Hash requester);
```

## Parameters
* **pack**:
* **item**:
* **requester**:

## Return value

## Research
```json
{
 "rva": "0x03C1A920",
 "calls": 578,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "143c1c340: finds the (pack, item) content entry, queues command 2 (the twin of 0x7191's command 1) and drops the script's record; scripts call it with the same (americasstory000, general_optimization_...) on cleanup."
}
```
