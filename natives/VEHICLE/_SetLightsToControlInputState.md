---
ns: VEHICLE
aliases: ["_SET_LIGHTS_STATE_BY_INDEX"]
confidence: rage.tools iter1-medium
---
## _SET_LIGHTS_TO_CONTROL_INPUT_STATE

```c
// 0xE4DD7ADCA161102B
void _SET_LIGHTS_TO_CONTROL_INPUT_STATE(Vehicle p0, Hash p1, BOOL p2, int p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x04A90380",
 "calls": 5,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x04A90380 (6/0): twin of _SET_LIGHTS_STATE (0x322D) calling 0x144aa1570(..., explicit=0), reading state via control-input 0x14006bd00 and applying via 0x14006d920 on lights comp 0x144e9dbe0. Called after _CLEAR_NAMED_VEHICLE_CONTROL_INPUT in gangexecution/shared.cs."
}
```
