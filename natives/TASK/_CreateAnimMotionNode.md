---
ns: TASK
aliases: ["_CREATE_SUBNETWORK_WITH_PARAMS_13", "_CREATE_ANIM_SUBNETWORK_NODE"]
confidence: rage.tools estimate low
---
## _CREATE_ANIM_MOTION_NODE

```c
// 0xE977B07DE268D581
Any _CREATE_ANIM_MOTION_NODE(Hash p0, Any* p1, int p2, int p3, float p4, int p5, int p6, int p7, Vector3 p8, Vector3 p9, BOOL p10);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **p8**:
* **p9**:
* **p10**:

## Return value

## Research
```json
{
 "rva": "0x04952EF0",
 "calls": 1,
 "arg_cells": 13,
 "return_cells": 1,
 "evidence": "LOW: 145e86770 returns 0 without the 0x6E04 object, else builds a 0x140 node (vtable 14669d580) from a copy of it, ints and two normalised quaternions; 13-cell form of 0xE977B07B; script passes it to Method_18(...,0xF8730DE0)"
}
```
