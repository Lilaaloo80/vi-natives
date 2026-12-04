---
ns: PED
aliases: ["_CLEAR_DAMAGE_OVERRIDES_FOR_PED"]
confidence: rage.tools iter1-medium
---
## _CLEAR_CUSTOM_PHYSICS_FLAG_FOR_PED

```c
// 0x7C2F08A9C0A19B60
void _CLEAR_CUSTOM_PHYSICS_FLAG_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC78C0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04BC78C0->144beec00 clears bit 4 (&0xef) of +0x10 on ped physics/ragdoll ECS comp 0x38 (1450f21c0); mistermangrovehelicopterhunt calls after SET_PED_CAN_RAGDOLL(true), combat scripts after melee/target clears. Not CLEAR_COVER_POINT_FOR_PED; sorts after _CLEAR_BUDDY_BLIP."
}
```
