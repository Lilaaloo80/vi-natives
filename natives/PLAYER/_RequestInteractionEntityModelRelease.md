---
ns: PLAYER
aliases: ["_REQUEST_INTERACTION_DATA_RELEASE"]
confidence: rage.tools iter2-medium
---
## _REQUEST_INTERACTION_ENTITY_MODEL_RELEASE

```c
// 0xE41ABC868C0EEA17
void _REQUEST_INTERACTION_ENTITY_MODEL_RELEASE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045057D0",
 "calls": 20,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Removes the 64-bit model key from interaction manager +0x7be0 set (count +0x7bf0) that _ADD_INTERACTION_ENTITY_MODEL fills; scripts pair the two with the same GET_ENTITY_MODEL/literal. Window BLOCKER_RELEASE<x<GROUP_REMOVE_OPTION"
}
```
