---
ns: MISC
aliases: ["UPDATE_TASK_SWEEP_AIM_POSITION", "_UPDATE_SCRIPT_INSTANCE_COORDS", "_UPDATE_TASK_SWEEP_AIM_POSITION"]
confidence: rage.tools iter1-medium
---
## _UPDATE_SCRIPT_INSTANCE_POSITION

```c
// 0x2018D503E01EC7B9
void _UPDATE_SCRIPT_INSTANCE_POSITION(Any p0, Any p1, Vector3 p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A96C70",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04A96C70->145b3b7c0 keys 2-cell System.Guid (SharedBy58_SetRain), finds record in script-instance map DAT_14a922d08/d10 (14554fa30) & writes Vector3 at +0x30 (1456f42e0); gamemodes calls before _TRY_CHECK_GUID_INSTANCE_READY. Not TASK::UPDATE_TASK_SWEEP_AIM_POSITION."
}
```
