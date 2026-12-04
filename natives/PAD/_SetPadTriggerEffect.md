---
ns: PAD
aliases: ["_SET_NAMED_STATE_VALUE", "_SET_INPUT_PRESET"]
confidence: rage.tools estimate low
---
## _SET_PAD_TRIGGER_EFFECT

```c
// 0x5E0E983A5EDC26DE
void _SET_PAD_TRIGGER_EFFECT(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD7750",
 "calls": 137,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: looks hash1 up in input registry 14ab77b90; on a kind-1 entry calls vfunc +0x50(hash2). Hash1 in L/R pairs, hash2 a preset (e.g. Choke); paired with SET/STOP_CONTROL_SHAKE, cleared by 0x3C57. _SET_OUTFIT_* < name < SET_PED_ACCURACY"
}
```
