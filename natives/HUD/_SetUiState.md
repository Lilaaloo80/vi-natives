---
ns: HUD
aliases: ["_SET_UI_WANTED_STATE"]
confidence: rage.tools estimate low
---
## _SET_UI_STATE

```c
// 0xBCE56FD471D1867C
void _SET_UI_STATE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF96A0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores the hash at 14ab73228+0x3128, beside _SET_UI_STATE_COLOUR (+0x312c, sorts before it) and _SET_SCRIPT_UI_STATE_HASH (+0x311c, called right after it with the incident state). Noun guessed."
}
```
