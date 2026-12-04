---
ns: GRAPHICS
aliases: ["_TRIGGER_PARTICLE_FX_NON_LOOPED_ON_ENTITY"]
confidence: rage.tools iter1-high
---
## _START_PARTICLE_FX_NON_LOOPED_ON_ENTITY

```c
// 0xECCBF9DEA3198DF7
BOOL _START_PARTICLE_FX_NON_LOOPED_ON_ENTITY(Hash p0, Entity p1, Vector3 p2, Vector3 p3, float p4, BOOL p5, BOOL p6, BOOL p7, BOOL p8, int p9);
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

## Return value

## Research
```json
{
 "rva": "0x03C17A30",
 "calls": 11,
 "arg_cells": 13,
 "return_cells": 1,
 "evidence": "0x03C17A30->143c22040 calls SharedBy3_TriggerParticleFxNonLoopedOnEntity(hasEntity=1) without boneIndex, resolves entity+drawable, consumes 0x1492d793c, calls FUN_1429849e0; 13/1 cells match looped twin 0x5841 and GTA V/RDR2 official native. [skeptic: 13 cells vs GTA V/RDR3 11 (Vector3=2): 2 extra trailing cells (one u"
}
```
