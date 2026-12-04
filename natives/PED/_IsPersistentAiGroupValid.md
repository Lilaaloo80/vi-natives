---
ns: PED
aliases: ["_IS_POOLED_AUDIO_HANDLE_VALID", "_IS_PERSISTENT_SCRIPT_HANDLE_VALID"]
confidence: rage.tools estimate low
---
## _IS_PERSISTENT_AI_GROUP_VALID

```c
// 0x4209689154932E5E
BOOL _IS_PERSISTENT_AI_GROUP_VALID(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF65E0",
 "calls": 46,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: non-null handle resolved by the AI group resolver, returns !byte +0x1d8 of the 0x1F0 group object. Scripts recreate via _CREATE_EMPTY_AI_GROUP + _ADD_MEMBER_TO_AI_GROUP when false. Must sort IS_PED_USING_.. < x < _IS_PLATFORM_VEHICLE."
}
```
