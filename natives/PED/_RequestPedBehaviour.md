---
ns: PED
aliases: ["_REQUEST_PED_STATE"]
confidence: rage.tools iter2-medium
---
## _REQUEST_PED_BEHAVIOUR

```c
// 0x8618285D86AEC909
void _REQUEST_PED_BEHAVIOUR(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C23C0",
 "calls": 28,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Ped comp 0x40: allocates a pooled object, releases the old one at +0x220, inits it with the hash; syntheticslab calls it only when _IS_PED_RUNNING_BEHAVIOUR_OF_TYPE(ped,same hash) is false. Sorts _REQUEST_CARRIED_ENTITY_SLOT < x < REQUEST_STREAMED_TXD."
}
```
