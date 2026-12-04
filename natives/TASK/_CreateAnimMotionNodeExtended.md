---
ns: TASK
aliases: ["_CREATE_SUBNETWORK_WITH_PARAMS_20", "_CREATE_ANIM_SUBNETWORK_NODE_EXTENDED"]
confidence: rage.tools estimate low
---
## _CREATE_ANIM_MOTION_NODE_EXTENDED

```c
// 0xE977B07BE268D581
Any _CREATE_ANIM_MOTION_NODE_EXTENDED(Hash p0, Any* p1, int p2, int p3, float p4, int p5, int p6, int p7, Vector3 p8, Vector3 p9, float p10, float p11, int p12, int p13, float p14, float p15, float p16, BOOL p17);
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
* **p11**:
* **p12**:
* **p13**:
* **p14**:
* **p15**:
* **p16**:
* **p17**:

## Return value

## Research
```json
{
 "rva": "0x04952FA0",
 "calls": 1,
 "arg_cells": 20,
 "return_cells": 1,
 "evidence": "LOW: 145e864b0, 20-cell form of 0xE977B07D: same 0x6E04 object copy and two quaternions plus floats/ints and a flag word the script builds from five bools; result fed to Method_18(...,0xF8730DE0)"
}
```
