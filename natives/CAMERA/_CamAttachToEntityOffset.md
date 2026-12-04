---
ns: CAMERA
confidence: rage.tools exe-ghidra-medium
---
## _CAM_ATTACH_TO_ENTITY_OFFSET

```c
// 0x9649072BAF011119
void _CAM_ATTACH_TO_ENTITY_OFFSET(Cam cam, Entity p1, Vector3 offset);
```

## Parameters
* **cam**:
* **p1**:
* **offset**:

## Research
```json
{
 "rva": "0x03CCDA30",
 "calls": 16,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "143cead50 resolves the entity and the camera (DOES_CAM_EXIST getter), allocates a 0x70 attach transform at cam +0xd0 and stores the offset; sits after _CAM_ATTACH_TO_ENTITY_AT_CURRENT_POSITION."
}
```
