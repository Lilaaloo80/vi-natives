---
ns: GRAPHICS
aliases: ["_TRIGGER_PARTICLE_FX_NON_LOOPED_ON_ENTITY_BONE"]
confidence: rage.tools iter1-high
---
## _START_PARTICLE_FX_NON_LOOPED_ON_ENTITY_BONE

```c
// 0x57CE79C1E5D77DA6
BOOL _START_PARTICLE_FX_NON_LOOPED_ON_ENTITY_BONE(Hash p0, Entity p1, int p2, Vector3 p3, Vector3 p4, float p5, BOOL p6, BOOL p7, BOOL p8, BOOL p9, int p10);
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
 "rva": "0x03C17950",
 "calls": 10,
 "arg_cells": 14,
 "return_cells": 1,
 "evidence": "0x03C17950->143c22240 calls SharedBy3_TriggerParticleFxNonLoopedOnEntity(hasEntity=1) with boneIndex, resolves entity+drawable, consumes USE_PARTICLE_FX_ASSET global 0x1492d793c, calls FUN_1429849e0; 14/1 cells match looped twin 0x4F8D and GTA V official native. [skeptic: 14 cells vs GTA V 12 (Vector3=2): bone moved be"
}
```
