---
ns: PERSCHAR
aliases: ["_FORCE_DESPAWN_PERSCHAR"]
confidence: rage.tools exe-ghidra-medium
---
## _FLAG_PERSCHAR_FOR_DESPAWN

```c
// 0x093C2D7884DFB077
void _FLAG_PERSCHAR_FOR_DESPAWN(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC9DC0",
 "calls": 657,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "perschar record: despawns each group member, releases ped/vehicle handles +0x38/+0x40, sets despawn byte +0x1a0 recursively; scripts (657 calls, guide name FORCE_DESPAWN_PERSCHAR) call it before _DISABLE_PERSISTENT_CHARACTER; name kept in window [RDR2 same native: _FORCE_DESPAWN_PERSCHAR] [RDR2 same native: _FORCE_DESP"
}
```
