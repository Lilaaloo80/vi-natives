---
ns: COLLECTABLE
aliases: ["COLLECTABLE_HAS_ITEM_BEEN_FOUND"]
confidence: rage.tools estimate low
---
## _COLLECTABLE_GET_PART_FOUND

```c
// 0x83425A3D6CC38D18
BOOL _COLLECTABLE_GET_PART_FOUND(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CCF220",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: resolves the collectable save record (flag 0) and returns its vfunc +0x60(index) bool; gamemodes exposes it beside _COLLECTABLE_GET_NUM_FOUND(c) in one interface. Order _GET_NUM_FOUND.._GET_REGION; 'part' guessed"
}
```
