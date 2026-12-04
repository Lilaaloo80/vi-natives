---
ns: POPULATION
aliases: ["_SET_AMBIENT_SPAWN_GROUP_ENABLED"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_AMBIENT_SPAWN_GROUP_ACTIVE

```c
// 0xC049EED3DA515380
void _SET_AMBIENT_SPAWN_GROUP_ACTIVE(int group, BOOL toggle);
```

## Parameters
* **group**:
* **toggle**:

## Research
```json
{
 "rva": "0x045060B0",
 "calls": 248,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(group, bool): toggles +0xED of spawn group 0x14a951d08[group]; off despawns every entry and clears the current-group pointers, on repopulates; tracks changed groups; scripts get the group from 0xE8A7 at coords"
}
```
