---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_POINT_DIALOGUE_CONTEXT

```c
// 0x095E71ED26659C90
void _SET_PLAYER_ACTION_POINT_DIALOGUE_CONTEXT(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045074B0",
 "calls": 529,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on the interaction group a nonzero hash queues command 0x146625cf0; 529 sites pass speaker-type hashes (\"law\"+gender, bank_teller, gang_s4s) or 0xA8EB's character hash. Sorts PointContextName<X<PromptHoldTiming"
}
```
