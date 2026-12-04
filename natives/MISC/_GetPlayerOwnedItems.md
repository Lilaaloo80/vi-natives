---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_PLAYER_OWNED_ITEMS

```c
// 0x8F82310ED7195F38
Any _GET_PLAYER_OWNED_ITEMS();
```

## Return value

## Research
```json
{
 "rva": "0x0445E780",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: local-player twin of B2D3: hash array (class 0xFB9ED3D4) filled through 141d8e6d0, the local-character helper GET_PLAYER_SWITCH_TYPE shares; shared.cs iterates it. Sorts before GET_PLAYER_SHORT_SWITCH_STATE"
}
```
