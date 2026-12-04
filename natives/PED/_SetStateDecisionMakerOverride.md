---
ns: PED
aliases: ["_SET_PED_KEEP_SCENARIO_STATE", "_SET_PED_USE_AMBIENT_DECISION_MAKER"]
confidence: rage.tools iter1-medium
---
## _SET_STATE_DECISION_MAKER_OVERRIDE

```c
// 0x7D90D2B4E5F7B682
void _SET_STATE_DECISION_MAKER_OVERRIDE(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDB9A0",
 "calls": 31,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BDB9A0->0x04BDF3C0 writes bool at ped comp 0x40 +0x18C; on derived state change (0x00686420) sets/clears decision-maker override slot 6 (0x6F5695AC/0xF5C1F82C at +0x6860); scripts pass 0 before combat (bankheistprepstealsafe.cs); fits SetStamina..SetTarget window."
}
```
