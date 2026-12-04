---
ns: CAMERA
confidence: rage.tools iter2-medium
---
## _CREATE_CAMERA_DATA_REQUEST

```c
// 0x15235934F23A5F99
Any _CREATE_CAMERA_DATA_REQUEST();
```

## Return value

## Research
```json
{
 "rva": "0x03212B70",
 "calls": 449,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0-arg factory of class 0xAAA7E6EBA356DC53; methods decode to Load/IsLoaded/Start/Stop/IsRunning; 449 sites .Load(&{dict,name}) after _LOAD_CAMERA_DATA_DICT, poll .IsLoaded(), .Start(&ref)."
}
```
