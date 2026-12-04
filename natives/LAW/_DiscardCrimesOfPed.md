---
ns: LAW
confidence: rage.tools estimate low
---
## _DISCARD_CRIMES_OF_PED

```c
// 0x26C0FED09E467C98
void _DISCARD_CRIMES_OF_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E83C20",
 "calls": 92,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: (ped) resets the ped law component (helper shared with CLEAR_PLAYER_WANTED_LEVEL) then 141abe910(site, ped) on every robbery site 0x14ab767f0 (drops ped, posts 0x11F803DE); scripts call it after CLEAR_PLAYER_WANTED_LEVEL; window Disable..DoesItem."
}
```
