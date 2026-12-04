---
ns: ENTITY
aliases: ["SET_WAIT_FOR_COLLISIONS_BEFORE_PROBE", "_SET_PARTICLE_FX_SUPPRESSED_ON_ENTITY"]
confidence: rage.tools iter1-medium
---
## _SET_WAIT_FOR_COLLISIONS_BEFORE_PROBE

```c
// 0xC556D3E2BE065033
void _SET_WAIT_FOR_COLLISIONS_BEFORE_PROBE(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16AD0",
 "calls": 29,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C16AD0->145b3e030 resolves dynamic entity, gets/creates portal-tracker comp 141d65440 (skipping creation when false via 14501ce00) and sets bit 3 of +0x10 (3/0); 29 calls; unique GTA V/Gen9 official ENTITY match in window. [skeptic: Sets a bit on a lazily made entity extension not shown to be a portal tracker; neig"
}
```
