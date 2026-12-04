---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_PED_TIMED_LAW_EXEMPTION

```c
// 0x2353393EF86BDFC2
void _SET_PED_TIMED_LAW_EXEMPTION(Ped p0, Hash p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C1B460",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: same chain as 0xA3DD; 14301c240 adds (id, hours*3600) to the ped law component list +0x55a0, id 0 = jurisdiction area under the ped; switchscenes passes (PLAYER_PED_ID,0,0). Noun guessed."
}
```
