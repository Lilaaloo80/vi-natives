---
ns: MAP
aliases: ["GET_PLAYER_CASH", "_GET_OBJECTIVE_BLIP_SPRITE"]
confidence: rage.tools iter2-medium
---
## _GET_OR_CREATE_BLIP_FOR_LOCATION

```c
// 0xA1A61CD4B04C12D2
Blip _GET_OR_CREATE_BLIP_FOR_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E86B30",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Key -> cached blip id in map 0x1498f8140; else location record (142f04fe0) blip, else entry (142b14cf0) style +0xc via _BLIP_ADD_FOR_STYLE core, sprite +8 via SET_BLIP_SPRITE core, caches and returns blip +0x140. Window GetObjectFrom.. < x < GetOutfit.."
}
```
