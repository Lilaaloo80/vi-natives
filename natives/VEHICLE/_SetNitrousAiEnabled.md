---
ns: VEHICLE
aliases: ["_SET_OFFSCREEN_RESPAWN_BEHIND_ENTITY"]
confidence: rage.tools estimate low
---
## _SET_NITROUS_AI_ENABLED

```c
// 0x9399B76927E69743
BOOL _SET_NITROUS_AI_ENABLED(Vehicle p0, BOOL p1, Any p2, Any p3, Any p4, Any p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x04A90730",
 "calls": 4,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "LOW: vehicle drive task 0x1df: +0x5d8 = bool, 28-byte params (times 5000/1000, 0.75) to +0x5dc; returns true if the task exists. freewaychallenge calls it after _OVERRIDE_NITROUS_CAPACITY and _SET_NITROUS_LEVEL. Sorts before _SET_NITROUS_LEVEL."
}
```
