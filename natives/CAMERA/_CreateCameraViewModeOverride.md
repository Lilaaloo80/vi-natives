---
ns: CAMERA
aliases: ["_CREATE_DISCOVERABLE_TRACKER", "_CREATE_DIALOGUE_CONTROLLER"]
confidence: rage.tools estimate low
---
## _CREATE_CAMERA_VIEW_MODE_OVERRIDE

```c
// 0xAC1459FCF4E74606
Any _CREATE_CAMERA_VIEW_MODE_OVERRIDE();
```

## Return value

## Research
```json
{
 "rva": "0x03212B20",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0-arg factory of class 0xD6A873764C722D6E; methods decode to DisableBonnetCamera/ForceBonnetCamera/BlockTransitionFx (6 unknown); introboatchase calls .DisableBonnetCamera(0). Noun from those methods."
}
```
