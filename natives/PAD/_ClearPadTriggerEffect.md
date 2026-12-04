---
ns: PAD
aliases: ["_CLEAR_INPUT_STATE_OVERRIDE"]
confidence: rage.tools estimate low
---
## _CLEAR_PAD_TRIGGER_EFFECT

```c
// 0x3C57127C15FAD15A
void _CLEAR_PAD_TRIGGER_EFFECT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC7BD0",
 "calls": 110,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: finds the hash in input registry 14ab77b90; for a kind-1 entry clears its active byte +0x18. Undoes 0x5E0E on the same paired hashes (0x3F382688/0x9B12DBFC); co-occurs with control shake. Noun guessed; _CLEAR_IDLE_.. < name < CLEAR_PED_BLOOD"
}
```
