---
ns: TASK
confidence: rage.tools estimate low
---
## _REQUESTED_SCENARIOS_ARE_LOADED

```c
// 0x24275406D0F56DF7
BOOL _REQUESTED_SCENARIOS_ARE_LOADED(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044612E0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: walks scenario point manager 14ab5d000 groups (+0x2940/+0x2948); false if a point with level >= arg has an unloaded asset or its scenario info state != 5. Script calls (0) and retries on a 500 ms timer. Window RequestThreadExit..ResetScenario."
}
```
