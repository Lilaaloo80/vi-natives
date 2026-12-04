---
ns: GRAPHICS
aliases: ["_CREATE_DECAL_WITH_ENTITY"]
confidence: rage.tools estimate low
---
## _CREATE_DYNAMIC_TRACKING_TRAIL

```c
// 0xD0487A38CFFAC0C9
int _CREATE_DYNAMIC_TRACKING_TRAIL(Vector3 p0, Vector3 p1, float p2, float p3, BOOL p4, float p5, float p6, float p7, BOOL p8, Entity p9, float p10, float p11, float p12, float p13);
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

## Return value

## Research
```json
{
 "rva": "0x03C06940",
 "calls": 1,
 "arg_cells": 17,
 "return_cells": 1,
 "evidence": "LOW: queues a 0xa0-byte record (vtable 14637adc8, pos, vec, sizes, optional entity) into the 32-slot id-sorted store 0x1492aefa0 and returns its id; 0x1048 detaches the entity from the same id. Noun shared with the twin; sorts _CONTROL_..<x<_CREATE_MARKER."
}
```
