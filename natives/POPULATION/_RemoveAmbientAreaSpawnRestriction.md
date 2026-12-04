---
ns: POPULATION
aliases: ["_REMOVE_AMBIENT_AREA_EXTENSION", "_REMOVE_AMBIENT_AREA_RESTRICTION"]
confidence: rage.tools estimate low
---
## _REMOVE_AMBIENT_AREA_SPAWN_RESTRICTION

```c
// 0x33E6427C2AD626D6
void _REMOVE_AMBIENT_AREA_SPAWN_RESTRICTION(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045054B0",
 "calls": 63,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: resolves a script area and removes its ext 5 if +0x88==1, undoing ADD_AMBIENT_SPAWN_RESTRICTION. ..SPAWN_.. sorted after next Avoidance and PedFilter; AREA_SPAWN fits RemoveAllAmbientR..<x<RemoveAmbientAvoidance. ADD can't take AREA (BlockingSphere)."
}
```
