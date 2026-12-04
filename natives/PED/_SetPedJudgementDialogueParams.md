---
ns: PED
aliases: ["_SET_PED_JOB_STATE"]
confidence: rage.tools estimate low
---
## _SET_PED_JUDGEMENT_DIALOGUE_PARAMS

```c
// 0xA65A49DF750B91AE
void _SET_PED_JUDGEMENT_DIALOGUE_PARAMS(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD9460",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: stores the hash at +0x2e8 of the component whose +0x2e0 _SET_PED_JUDGEMENT_PERSONALITY sets (0 -> hash of \"\"); cashier scripts pass 0, SPEECH_PARAMS_STANDARD 0x3CA9FB81, SPEECH_PARAMS_ALLOW_REPEAT 0xB53AC261. Sorts before JUDGEMENT_PERSONALITY."
}
```
