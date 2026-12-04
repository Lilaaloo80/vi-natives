---
ns: PED
aliases: ["_ENABLE_AI_GROUP_SECTION", "_CLEAR_ENTITY_GROUP_SECTION"]
confidence: rage.tools estimate low
---
## _CLEAR_SECTION_OF_AI_GROUP

```c
// 0xBD6EFF58FEBCBE8E
void _CLEAR_SECTION_OF_AI_GROUP(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF2A40",
 "calls": 1909,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: on the 0x9E92 AI group, section<4 (0x290 records at +0x1E0): resets hash to 0x82CD457E, clears complete/executing bytes read by IS_AI_GROUP_SECTION_COMPLETE/IS_EXECUTING_AI_GROUP_SECTION, reapplies; 1903 calls with 0; window CLEAR_D..CLEAR_V"
}
```
