---
ns: VEHICLE
aliases: ["_CREATE_VEHICLE_ASYNC"]
confidence: rage.tools iter1-high
---
## _CREATE_TRAIN_ASYNC

```c
// 0xD726B338CE1546BF
Any _CREATE_TRAIN_ASYNC(Hash trainConfig, Any p1, Vector3 coords, Any p3, Any p4, Any cancelToken, int typeHandle);
```

## Parameters
* **trainConfig**:
* **p1**:
* **coords**:
* **p3**:
* **p4**:
* **cancelToken**:
* **typeHandle**:

## Return value

## Research
```json
{
 "rva": "0x04A801F0",
 "calls": 1,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "0x04A801F0 (impl 0x04ab94c0): FUN_144ab96f0 resolves train config via SharedBy4_GetNumCarsFromTrainConfig & car count 0x143126940; shares train counters 0x147f56214/8 w/ _HAS_SPACE_FOR_MISSION_TRAIN (guards shared.cs:256962); precedes _CREATE_VEHICLE_FROM_SETUP_ASYNC."
}
```
