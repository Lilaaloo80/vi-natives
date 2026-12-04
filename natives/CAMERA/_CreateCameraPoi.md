---
ns: CAMERA
aliases: ["_CREATE_MISSION_ENTITY_SET"]
confidence: rage.tools iter2-medium
---
## _CREATE_CAMERA_POI

```c
// 0x4801FE7000EA8EFD
Any _CREATE_CAMERA_POI();
```

## Return value

## Research
```json
{
 "rva": "0x03212CB0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0-arg factory of class 0xD896F48C41E9348F; methods decode to StartPOI/StopPOI/AddPOIEntity/RemovePOIEntity/IsRunning; StartPOI takes a {hash,hash} pair like camera data refs; camera ns inferred."
}
```
