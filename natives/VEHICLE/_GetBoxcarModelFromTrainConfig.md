---
ns: VEHICLE
aliases: ["_GET_TRAIN_MODEL_FROM_TRAIN_CONFIG_BY_CAR_INDEX", "_GET_CARRIAGE_MODEL_FROM_TRAIN_CONFIG"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_BOXCAR_MODEL_FROM_TRAIN_CONFIG

```c
// 0x60660F2A720A095E
Hash _GET_BOXCAR_MODEL_FROM_TRAIN_CONFIG(Hash trainConfig, int carIndex);
```

## Parameters
* **trainConfig**:
* **carIndex**:

## Return value

## Research
```json
{
 "rva": "0x04A82370",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Finds the train config by hash (helper shared with _GET_NUM_CARS_FROM_TRAIN_CONFIG) and returns the model hash of car N (entry +0x20 list, stride 0x28). Scripts REQUEST_MODEL / HAS_MODEL_LOADED it for i < num cars. Name bent to fit the sort window. [RDR2 same native: _GET_TRAIN_MODEL_FROM_TRAIN_CONFIG_BY_CAR_INDEX] [RD"
}
```
