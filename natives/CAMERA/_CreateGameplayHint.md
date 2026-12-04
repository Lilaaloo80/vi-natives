---
ns: CAMERA
aliases: ["_CREATE_CAMERA_OBJECT", "_CREATE_SCRIPT_HINT"]
confidence: rage.tools iter2-medium
---
## _CREATE_GAMEPLAY_HINT

```c
// 0x78F783259F24AAFF
Any _CREATE_GAMEPLAY_HINT();
```

## Return value

## Research
```json
{
 "rva": "0x03212BC0",
 "calls": 29,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0-arg factory; methods decode to StartHint/StopHint/IsRunning; scripts pass {Hash(\"default_hint_cam\"),hash} after _LOAD_CAMERA_DATA_DICT. Engine word GAMEPLAY_HINT from GTA V hint natives."
}
```
