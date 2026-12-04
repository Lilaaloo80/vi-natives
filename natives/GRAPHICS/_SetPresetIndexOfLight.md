---
ns: GRAPHICS
aliases: ["_SET_POSITIONED_LIGHT_DEFINITION"]
confidence: rage.tools iter2-medium
---
## _SET_PRESET_INDEX_OF_LIGHT

```c
// 0x0321DB0FF7E8A7FE
void _SET_PRESET_INDEX_OF_LIGHT(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045086D0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Light record (DAT_14a02d000+0x28, stride 0x90) byte +0x44 = preset, then copies the preset's flags, intensity, colour, area, angles into the record, dirty +0x80. Twin of _GET_PRESET_INDEX_OF_LIGHT (+0x44); sorts after _SET_PLAYER_WATCH_TARGET."
}
```
