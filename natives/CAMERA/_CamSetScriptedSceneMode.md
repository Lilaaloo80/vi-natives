---
ns: CAMERA
aliases: ["_CAM_SET_GAMEPLAY_DIRECTOR_FLAG"]
confidence: rage.tools estimate low
---
## _CAM_SET_SCRIPTED_SCENE_MODE

```c
// 0xB1C4929E3F0CECF8
void _CAM_SET_SCRIPTED_SCENE_MODE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CCDC90",
 "calls": 161,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf store of the bool to byte +0xa93 of the gameplay camera director (0x1499fece8, getter 145073c10); consumer not traced. Scripts set 1 at scene start beside SET_PED_CONFIG_FLAG/control requests, 0 at end. Sorts after _CAM_SET_GAMEPLAY_WORLD_HEADING."
}
```
