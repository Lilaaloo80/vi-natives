---
ns: VEHICLE
aliases: ["_HAS_STREAMED_MODEL_LOADED"]
confidence: rage.tools exe-ghidra-medium
---
## _HAS_SPACE_FOR_MISSION_TRAIN

```c
// 0x45D0C48719C61BB6
BOOL _HAS_SPACE_FOR_MISSION_TRAIN(int trainConfig);
```

## Parameters
* **trainConfig**:

## Return value

## Research
```json
{
 "rva": "0x04A88310",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "train config hash -> index (shared with _GET_NUM_CARS_FROM_TRAIN_CONFIG); true when vehicle pools have room for cars+1 and enough free train slots; script checks it before creating"
}
```
