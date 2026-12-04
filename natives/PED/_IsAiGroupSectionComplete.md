---
ns: PED
aliases: ["_HAS_AI_GROUP_SECTION_COMPLETED"]
confidence: rage.tools iter2-medium
---
## _IS_AI_GROUP_SECTION_COMPLETE

```c
// 0x5CA5CEF4405ADB37
BOOL _IS_AI_GROUP_SECTION_COMPLETE(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF5210",
 "calls": 378,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "AI group handle, section<4 and < count +0x1E8, returns byte +0x27C of section (stride 0x290); twin _IS_EXECUTING_AI_GROUP_SECTION reads +0x27E. Scripts print the objective once true. Sorts before IS_AMBIENT_SPEECH_PLAYING."
}
```
