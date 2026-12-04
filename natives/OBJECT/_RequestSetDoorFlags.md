---
ns: OBJECT
aliases: ["_REQUEST_DOOR_FLAGS"]
confidence: rage.tools exe-ghidra-medium
---
## _REQUEST_SET_DOOR_FLAGS

```c
// 0x395269F19E3F424E
void _REQUEST_SET_DOOR_FLAGS(Any door, BOOL scripted, int flagsToSet, int flagsMask, int flagsExtra);
```

## Parameters
* **door**:
* **scripted**:
* **flagsToSet**:
* **flagsMask**:
* **flagsExtra**:

## Research
```json
{
 "rva": "0x03CD5FF0",
 "calls": 3174,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Looks up the door (SharedBy33_CloseDoor) and submits a 3-int flag request with priority (bool + 7) via FUN_141360120; 3188 script calls pass _GET_DOOR_FROM_HASH and a door-flags struct, often after _CLEAR_DOOR_FLAGS_REQUEST."
}
```
