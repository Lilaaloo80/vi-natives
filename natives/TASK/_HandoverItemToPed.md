---
ns: TASK
aliases: ["_GREET_PED", "_GIVE_PED_ITEM_TO_PED"]
confidence: rage.tools iter1-medium
---
## _HANDOVER_ITEM_TO_PED

```c
// 0x4FC294013F87E677
void _HANDOVER_ITEM_TO_PED(Ped p0, Ped p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044BF850",
 "calls": 5,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x044BF850->0x044f4b60: checks human_right_hand/human_left_hand slots (1436c4310, same class as _IS_HANDOVER_POSSIBLE 1436c4870), queues ScriptTaskTypes 0x31 (_0xCC6446AB); story000 calls with modes 1/2 before Hash(\"handover\") event. Sorts GET_SEQUENCE..HAS_STREAMED."
}
```
