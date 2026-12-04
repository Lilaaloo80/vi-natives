---
ns: PLAYER
aliases: ["GET_RANDOM_PED_MODEL_FOR_PLAYER"]
confidence: rage.tools estimate low
---
## _GET_STANDARD_NAME_HASH_FOR_PED_MODEL

```c
// 0xCE0179A02562841D
Hash _GET_STANDARD_NAME_HASH_FOR_PED_MODEL(Hash p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04501E70",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: (model,int,int): discoverable-name lookup returns the name when the player has discovered it, 0 for one category, else gender fallback 0x5524A1B5/0xB849CC12. Fits GetStandaloneInteractionEntity < x < GetStateOfObjectJoint."
}
```
