---
ns: PED
aliases: ["_WAS_PED_SPEECH_CONTEXT_IN_SLOT", "_DOES_PED_AUDIO_SLOT_CONTAIN_HASH"]
confidence: rage.tools iter2-medium
---
## _DOES_PED_AI_GROUP_SLOT_CONTAIN_HASH

```c
// 0x7BC29BDDF6231CC4
BOOL _DOES_PED_AI_GROUP_SLOT_CONTAIN_HASH(Ped p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BFAB20",
 "calls": 30,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Ped AI-group component (helper shared with _ADD/_REMOVE_MEMBER_TO/FROM_AI_GROUP, _DO_AI_GROUP_CLEANUP), slot<4 stride 0x570, scans list +0x4a0 for item +0x10==hash; scripts pair it with _IS_EXECUTING_AI_GROUP_SECTION."
}
```
