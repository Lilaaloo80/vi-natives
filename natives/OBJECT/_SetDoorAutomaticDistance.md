---
ns: OBJECT
confidence: rage.tools exe-ghidra-medium
---
## _SET_DOOR_AUTOMATIC_DISTANCE

```c
// 0xDD9AF6E8DA22B212
void _SET_DOOR_AUTOMATIC_DISTANCE(Any door, float distance);
```

## Parameters
* **door**:
* **distance**:

## Research
```json
{
 "rva": "0x03CD6D00",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "door component +0x40 -> stores the float as half at +0xE0, raising the cap +0xE2 (<=100) when exceeded; scripts set 8.0 or a global float on paired doors before _CLOSE_DOOR, like GTA V DOOR_SYSTEM_SET_AUTOMATIC_DISTANCE."
}
```
