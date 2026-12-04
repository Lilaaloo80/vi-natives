---
ns: VEHICLE
aliases: ["_PROTECT_ENTITY_FLAG_A", "_SET_VEHICLE_DAMAGE_FLAG_A"]
confidence: rage.tools iter1-medium
---
## _PROTECT_VEHICLE_DAMAGE_FLAG_1

```c
// 0x211100CAE409CC8F
void _PROTECT_VEHICLE_DAMAGE_FLAG_1(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C6B0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C6B0(impl 0x4aa5820) sets/clears damage-config flag 0x3e (bit 0x40000000 at +0x14 of comp 0x15, shared w/ SET_DISABLE_VEHICLE_ENGINE_FIRES); called w/ 1 in dirtracerfinale/planesmugglingdoublecross vehicle-proofing blocks. Shares ICF impl w/ 0x23A7; O..P band."
}
```
