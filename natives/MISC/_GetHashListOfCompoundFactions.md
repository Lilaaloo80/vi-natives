---
ns: MISC
aliases: ["_GET_GANG_HOSTILITIES"]
confidence: rage.tools estimate low
---
## _GET_HASH_LIST_OF_COMPOUND_FACTIONS

```c
// 0x8328220B8FBD3BF3
Any _GET_HASH_LIST_OF_COMPOUND_FACTIONS();
```

## Return value

## Research
```json
{
 "rva": "0x03C0ADF0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns a script array of every key of table 0x147bd1c88/90 that 0x8637 fills (faction -> compounds) and 0x8CC2 frees; caller loops it into _GET_FACTION_HOSTILITY_TIME timers. GetGameStateHashes<NAME<GetHeldItemUses forces the noun"
}
```
