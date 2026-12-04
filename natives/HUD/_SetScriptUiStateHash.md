---
ns: HUD
aliases: ["_SET_SCRIPT_LAW_MUSIC_STATE"]
confidence: rage.tools estimate low
---
## _SET_SCRIPT_UI_STATE_HASH

```c
// 0xA620727E5E485B16
void _SET_SCRIPT_UI_STATE_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF9380",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores the hash at music manager 14ab73228+0x311c, beside _SET_UI_STATE (+0x3128) and _SET_UI_STATE_COLOUR (+0x312c); shared.cs passes the new incident state hash right after _SET_UI_STATE. Kept with that family."
}
```
