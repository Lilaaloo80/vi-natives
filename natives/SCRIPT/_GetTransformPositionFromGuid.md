---
ns: SCRIPT
aliases: ["_GET_TRIGGER_COORDS_FROM_GUID"]
confidence: rage.tools estimate low
---
## _GET_TRANSFORM_POSITION_FROM_GUID

```c
// 0x80FEFC7717285E68
Vector3 _GET_TRANSFORM_POSITION_FROM_GUID(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A85FC0",
 "calls": 36,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: GUID keyed into content map DAT_14a922c08/c10, returns record Vector3 +0x30 (zero if absent); callers pass this thread's _GET_SCRIPT_THREAD_GUID and use it for _SET_POP_CONTROL_SPHERE/LOAD_SCENE_START_SPHERE. Window GET_TRAIN_CARRIAGE..CARGOBOB."
}
```
