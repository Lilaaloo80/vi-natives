---
ns: PED
confidence: rage.tools iter1-high
---
## _SET_PED_DEFENSIVE_SPHERE_ATTACHED_TO_ENTITY

```c
// 0x9BF4C613E7ABDE83
void _SET_PED_DEFENSIVE_SPHERE_ATTACHED_TO_ENTITY(Ped p0, Entity p1, Vector3 p2, float p3, BOOL p4, BOOL p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x03CD8180",
 "calls": 49,
 "arg_cells": 9,
 "return_cells": 0,
 "evidence": "Exact RDR2 community match PED::_SET_PED_DEFENSIVE_SPHERE_ATTACHED_TO_ENTITY (9/0). 0x03CD8180->0x143cdd260 uses ResolvePedRef+ResolveEntityRef (generic Entity, not Ped/Vehicle-only) then SharedBy3_TaskSetSphereDefensiveArea on +0x1b70. Fits _VOLUME..SET_PED_FIRING_PATTERN."
}
```
