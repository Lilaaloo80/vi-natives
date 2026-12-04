---
ns: PED
aliases: ["_SET_PED_INTERACTION_PERSONALITY"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_PED_JUDGEMENT_PERSONALITY

```c
// 0xF8EFA055DB37D109
void _SET_PED_JUDGEMENT_PERSONALITY(Ped p0, Hash personality);
```

## Parameters
* **p0**:
* **personality**:

## Research
```json
{
 "rva": "0x04BD94E0",
 "calls": 19,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped,hash): FUN_144be0d90 stores the hash at +0x2e0 of the event-response component next to 0xA65A's +0x2e8; scripts pass \"aggressive\", \"timid\", \"none\". Third-party name _SET_PED_INTERACTION_PERSONALITY sorts before SET_PED_IS_IGNORED_BY_AUTO_OPEN_DOORS. [RDR2 same native: _SET_PED_INTERACTION_PERSONALITY] [RDR2 same n"
}
```
