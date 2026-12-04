---
ns: AUDIO
aliases: ["_REMOVE_AUDIO_ITEM_OVERRIDE"]
confidence: rage.tools r1-medium
---
## _REMOVE_BLACKBOARD_VALUE

```c
// 0xBF1F301F1932F48A
void _REMOVE_BLACKBOARD_VALUE(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF7CA0",
 "calls": 54,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Erases (group,key) from map 147efe980/988 that _ADD_BLACKBOARD_BOOL/DATA_ARRAY/HASH write and the TRY_GET twins read. Was MISC::_REMOVE_ACTIVITY_EVENT; renamed to the family noun and AUDIO ns. Fits REGISTER_UNTIMED..REMOVE_CONVERSATION."
}
```
