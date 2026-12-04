---
ns: MISC
aliases: ["_RECORD_PRESET_STATE", "_RECORD_OUTCOME_FOR_GROUP"]
confidence: rage.tools iter2-medium
---
## _RECORD_OUTCOME_FOR_COOLDOWN

```c
// 0xDC95BE71AF6F1D75
void _RECORD_OUTCOME_FOR_COOLDOWN(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C980",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Looks the hash up in cooldown table 0x14a922f08, takes the outcome's duration (set by 0x161F) and starts that cooldown via 142b26940 scaled by 0x18F2 multipliers; scripts pass (\"cop\",2), (0x92D905B6,13) beside _TRY_START_COOLDOWN."
}
```
