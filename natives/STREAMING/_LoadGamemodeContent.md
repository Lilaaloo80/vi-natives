---
ns: STREAMING
aliases: ["_ACTIVATE_GAMEMODE_CONTENT"]
confidence: rage.tools exe-ghidra-medium
---
## _LOAD_GAMEMODE_CONTENT

```c
// 0x7191C011FD1040FD
BOOL _LOAD_GAMEMODE_CONTENT(Hash pack, Hash item, Hash requester);
```

## Parameters
* **pack**:
* **item**:
* **requester**:

## Return value

## Research
```json
{
 "rva": "0x03C1A050",
 "calls": 657,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "143c1e150 -> 1413c6ad0: finds the (pack, item) content entry and queues command 1 with the requester (default hash when 0), recorded per script; scripts pass (americasstory000, general_optimization_...) and undo it with 0xB058."
}
```
