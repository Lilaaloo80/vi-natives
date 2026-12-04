---
ns: PED
aliases: ["_IS_PRISONER"]
confidence: rage.tools exe-ghidra-consensus-3
---
## _IS_RAGDOLL_TIMER_ACTIVE_FOR_PED

```c
// 0x65E43BCA5614451F
BOOL _IS_RAGDOLL_TIMER_ACTIVE_FOR_PED(Ped ped);
```

Returns true while the game clock has not passed a timestamp stored in the ped's data, which a ped keeps after a recent ragdoll or push; false when the ped has no such data.

### Behaviour
The native compares the game clock (the value GET_GAME_TIMER returns) with an unsigned 32-bit timestamp kept in the ped's per-ped data, and returns true while the clock is less than or equal to it. It returns false for an invalid ped or a ped without that data.

### Usage
The only game script that calls it combines it with IS_PED_ON_VEHICLE to start a 5.5 second timer on a fleeing ped. What sets the timestamp was not identified, so the exact trigger is unconfirmed.

## Parameters
* **ped**: The ped to check.

## Return value
True while the ped's ragdoll timer has not expired.

## Research
```json
{
 "rva": "0x04BD2070",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns game time <= a timestamp field (+0x198) in the ped's data. Script ORs it with IS_PED_ON_VEHICLE before setting a decorator timer. Field meaning guessed. | third blind reading agrees: _IS_PUSH_TIMER_ACTIVE_FOR_PED"
}
```
