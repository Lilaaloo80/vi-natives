---
ns: TASK
aliases: ["_CLEAR_ITEM_INTERACTION_SECONDARY"]
confidence: rage.tools exe-ghidra-medium
---
## _TASK_CLEAR_ITEM_INTERACTION_SECONDARY

```c
// 0xB35C06B9018A1F95
Entity _TASK_CLEAR_ITEM_INTERACTION_SECONDARY(Ped p0, BOOL immediately, BOOL dropItem);
```

## Parameters
* **p0**:
* **immediately**:
* **dropItem**:

## Return value

## Research
```json
{
 "rva": "0x044BD150",
 "calls": 27,
 "arg_cells": 4,
 "return_cells": 2,
 "evidence": "ped item interaction (helpers shared with _TASK_CLEAR_ITEM_INTERACTION and _DESTROY_MOBILE_PHONE_FOR_PED); b2 detaches the held item as a pickup and returns its entity; scripts call it right after _TASK_CLEAR_ITEM_INTERACTION / phone task clears"
}
```
