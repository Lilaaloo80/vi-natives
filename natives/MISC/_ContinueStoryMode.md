---
ns: MISC
confidence: rage.tools iter1-high
---
## _CONTINUE_STORY_MODE

```c
// 0x5A927AB28C7653A7
void _CONTINUE_STORY_MODE();
```

## Research
```json
{
 "rva": "0x03CCF820",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x03CCF820->143ce9ba0 builds arg map {0x68155C83(Mode)=\"Story000\"} and launches 0x5B5EEFFE(\"story000\") via FUN_142931c20 on deeplink manager 0x147bb4f18. Called in story000.cs/gamemodes.cs; sits between _CONDITION_IS_ACTIVE and _CONVERT_DAY_FRACTION_TO_TIME."
}
```
