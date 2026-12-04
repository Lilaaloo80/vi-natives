---
ns: LAW
aliases: ["_SET_DISABLE_PLAYER_WANTED_LEVEL"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_WANTED_ACTION_IGNORED_FOR_PED

```c
// 0xC6E004E4798B2EC7
void _SET_WANTED_ACTION_IGNORED_FOR_PED(Ped p0, BOOL toggle);
```

## Parameters
* **p0**:
* **toggle**:

## Research
```json
{
 "rva": "0x03E91860",
 "calls": 65,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Sets bit 5 of +0x14 of the ped's law component; 65 calls set (player,1) each frame in missions to keep the player from gaining wanted (modpapi: _SET_DISABLE_PLAYER_WANTED_LEVEL, which breaks the sort order here). [RDR2 same native: _SET_DISABLE_PLAYER_WANTED_LEVEL] [RDR2 same native: _SET_DISABLE_PLAYER_WANTED_LEVEL] ["
}
```
