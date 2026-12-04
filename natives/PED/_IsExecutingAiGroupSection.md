---
ns: PED
aliases: ["_IS_AUDIO_GROUP_SLOT_ACTIVE"]
confidence: rage.tools iter1-medium
---
## _IS_EXECUTING_AI_GROUP_SECTION

```c
// 0x58F42912BE725C5A
BOOL _IS_EXECUTING_AI_GROUP_SECTION(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF5770",
 "calls": 144,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04BF5770/0x04C077E0 (3/1): resolves 0x9E92 AI group handle, checks sectionIndex<4 and returns section[idx]+0x27E (stride 0x290, twin of _IS_AI_GROUP_SECTION_COMPLETE +0x27C); 144 calls; not RDR3 IS_EVENT_IN_QUEUE."
}
```
