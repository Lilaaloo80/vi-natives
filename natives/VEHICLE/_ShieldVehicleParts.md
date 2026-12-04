---
ns: VEHICLE
aliases: ["SET_WHEELIE_ENABLED", "_SET_WHEELS_CAN_BREAK"]
confidence: rage.tools estimate low
---
## _SHIELD_VEHICLE_PARTS

```c
// 0x8FB505306D7A104C
void _SHIELD_VEHICLE_PARTS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A95440",
 "calls": 40,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle comp 144db7a10 (health/halt/stuck comp) dword +0x224 bit 4 = bool; set with SET_ENTITY_ONLY_DAMAGED_BY_PLAYER/INVINCIBLE/SET_VEHICLE_STRONG on escort vehicles, cleared at cleanup; pairs with _SHIELD_VEHICLE_PROOFS."
}
```
