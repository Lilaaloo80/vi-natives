---
ns: PED
aliases: ["_FORCE_ENTITY_SPEECH_ENABLED", "_EMPTY_ENTITY_GROUP"]
confidence: rage.tools iter2-medium
---
## _EMPTY_AI_GROUP

```c
// 0xBB80969118514B90
void _EMPTY_AI_GROUP(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF2B10",
 "calls": 17,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(group,bool) resets section 0 of the 0x9E92 AI group, then walks its member slots from last to first, releases each ped's state (bool), posts the removal event and clears the slot; group survives; called with 1 before 0xEB94; window CLEAR_V..FLUSH_"
}
```
