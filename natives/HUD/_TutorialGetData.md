---
ns: HUD
aliases: ["UI_FILLOUT_ITEM_DATA", "_UI_FILLOUT_ITEM_DATA"]
confidence: rage.tools iter2-medium
---
## _TUTORIAL_GET_DATA

```c
// 0x8459F1A210ACB326
BOOL _TUTORIAL_GET_DATA(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044CB570",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Looks the id up in table 149e24d70 (same as _GET_ALL_TUTORIAL_IDS); false if absent, else fills id, +0xc and an array of type 9B6A9021 = TutorialActionData plus flags into out. Sorts TRIGGER_SONAR_BLIP < x < UNCUFF_PED."
}
```
