---
ns: GRAPHICS
aliases: ["_GET_LOCAL_PLAYER_LIGHT_SLOT_SCALED"]
confidence: rage.tools estimate low
---
## _GET_LOCAL_PLAYER_LIGHT_PRESET_AREA_SCALED

```c
// 0xE3CE3A8A20411C7B
BOOL _GET_LOCAL_PLAYER_LIGHT_PRESET_AREA_SCALED(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FFE40",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: light preset table (DAT_14a02d000+0x10, stride 0x2C0) byte +0x2B4; gamemodes multiplies the eased intensity by light area height*width when true before _SET_LIGHT_INTENSITY. Sits in the GetLocalPlayer* run (after _IS_HANDLE_VALID), forcing the odd noun."
}
```
