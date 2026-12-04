---
ns: PLAYER
aliases: ["_REMOVE_ALL_BLOCKING_SPHERES_NEAR_COORD"]
confidence: rage.tools r1-medium
---
## _REMOVE_ALL_AMBIENT_NEARBY_BLOCKING_SPHERES

```c
// 0x0BEF45D465F8523F
void _REMOVE_ALL_AMBIENT_NEARBY_BLOCKING_SPHERES(Vector3 coords, float radius);
```

## Parameters
* **coords**:
* **radius**:

## Research
```json
{
 "rva": "0x045053F0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Removes every sphere within radius (squared) from list 0x149E439B0, the list 0xB339 _ADD_AMBIENT_BLOCKING_SPHERE fills and 0xC450 clears. RemoveAllB.. sorted after RemoveAllAmbientR..; now AmbientB<AmbientN<AmbientR and keeps the twin noun."
}
```
