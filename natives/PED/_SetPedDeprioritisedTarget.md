---
ns: PED
aliases: ["_SET_PED_ESCORT_CHARACTER", "_SET_PED_DIALOGUE_PROFILE"]
confidence: rage.tools estimate low
---
## _SET_PED_DEPRIORITISED_TARGET

```c
// 0x27BE6103257184C7
void _SET_PED_DEPRIORITISED_TARGET(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8240",
 "calls": 77,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: int +0x1040 of combat comp 0x2000f (added on demand), twin of 0x55B5 (+0x1058). Enemies get AI crew names (lucia/orca, kordell/francisco/nate) here and the player-side name in 0x55B5; noun guessed. Window D..FIRING_PATTERN."
}
```
