---
ns: PED
aliases: ["_SET_AS_COMPANION_OF_PED"]
confidence: rage.tools estimate low
---
## _SET_BLOCK_EVENTS_FOR_BUDDY_PEDS

```c
// 0xC753288C9B024633
void _SET_BLOCK_EVENTS_FOR_BUDDY_PEDS(Ped p0, Ped p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04BD5B20",
 "calls": 160,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: blocks non-temporary events on both peds, then joins the non-player ped to the player's Buddy component and companion group (+0x680) with two flags; 160 calls (player, perschar,1/0,1/0); window locked to SET_BLEEDING..SET_BLOCK_PED_*"
}
```
