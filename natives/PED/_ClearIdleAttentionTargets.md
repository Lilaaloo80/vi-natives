---
ns: PED
aliases: ["_CLEAR_IDLE_DECISION_OVERRIDE"]
confidence: rage.tools estimate low
---
## _CLEAR_IDLE_ATTENTION_TARGETS

```c
// 0x38CE207FD2689242
void _CLEAR_IDLE_ATTENTION_TARGETS(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC7B60",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: decision-maker comp 0x1A: zeroes count +0xD98 of the 3-ped list at +0xD68 that _SET_ATTENTION_TARGETS_FOR_PED fills, i.e. its clear twin; window/neighbours force ClearHandToHand..ClearInput, so 'idle' is a guess"
}
```
