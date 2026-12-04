---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_PERSCHAR_OWNED_ITEMS

```c
// 0xB2D3D1F420EDAE03
Any _GET_PERSCHAR_OWNED_ITEMS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445E730",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: character hash -> hash array (class 0xFB9ED3D4) filled by estate-block helper 142b21ab0; twin of 8F82 for any character. Scripts pass _GET_PLAYER_CHARACTER_HASH and match entries. Sorts GetPedUsingScenarioPoint..8F82"
}
```
