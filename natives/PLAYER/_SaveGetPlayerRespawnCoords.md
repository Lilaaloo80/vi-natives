---
ns: PLAYER
aliases: ["TRY_GET_PLAYER_CHARACTER_POSITION", "_SAVE_GET_PLAYER_ANCHOR_ENTITY"]
confidence: rage.tools estimate low
---
## _SAVE_GET_PLAYER_RESPAWN_COORDS

```c
// 0x96B4308CDB2AFE46
Vector3 _SAVE_GET_PLAYER_RESPAWN_COORDS();
```

## Return value

## Research
```json
{
 "rva": "0x04461C00",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 2,
 "evidence": "LOW: local player ped component +0x2e40 (also read by _SAVEGAME_IS_PERSCHAR_DATA_VALID): returns the vector at +0x10, zero when absent. story000 puts it in the save header's position slot where another case writes literal coords."
}
```
