---
ns: ENTITY
aliases: ["_CLEAR_PED_EMOTIONAL_STATE"]
confidence: rage.tools estimate low
---
## _CLEAR_PROMPT_CHARACTER_FOR_ENTITY

```c
// 0x3A650F2D87854D7D
void _CLEAR_PROMPT_CHARACTER_FOR_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E830F0",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: frees the inline/heap string at +0x28 of entity component 0x32 (same one 0xB565 writes) and zeroes it; scripts call it as the else-branch of 0xB565(ped,hash). Sorts before 0x7694; window CLEAR_OVERRIDE_WEATHER..CLEAR_ROOM_FOR_ENTITY"
}
```
