---
ns: PED
confidence: rage.tools estimate low
---
## _SET_PED_GAMEPLAY_FLAG

```c
// 0x1EA21DD31BB8EA95
void _SET_PED_GAMEPLAY_FLAG(Ped p0, int p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04BD8E60",
 "calls": 153,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: sets/clears bit flag in ped comp 0x20 bitset +0x2f0 (4th arg picks word +0x2f4); getter 0x2556 ORs both words, clear 0x25AB zeroes them. Twin 0x1E9D does +0x2f8. Window SET_PED_FORCE_AIM..SET_PED_GRAVITY; noun guessed."
}
```
