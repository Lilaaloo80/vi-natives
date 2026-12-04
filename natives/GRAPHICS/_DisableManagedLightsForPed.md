---
ns: GRAPHICS
aliases: ["_DISABLE_MOVABLE_LIGHTS_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _DISABLE_MANAGED_LIGHTS_FOR_PED

```c
// 0xE9017602FFA7F6F6
void _DISABLE_MANAGED_LIGHTS_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FE2C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Ped (type 3) only: removes entries keyed by the ped from light manager 0x14a02d000 ped list +0x3C/+0x40; inverse of 0xC696 (enable) at the same gamemodes call site. Window DISABLE_AMBIENT_ROAD_POPULATION..DISABLE_PLAYER_FIRING."
}
```
