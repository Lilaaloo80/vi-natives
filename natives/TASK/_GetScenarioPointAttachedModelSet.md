---
ns: TASK
aliases: ["_GET_SCENARIO_POINT_ATTACHED_MODEL"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_SCENARIO_POINT_ATTACHED_MODEL_SET

```c
// 0xDA0E3E5D29E9B856
Hash _GET_SCENARIO_POINT_ATTACHED_MODEL_SET(Entity scenarioPoint);
```

## Parameters
* **scenarioPoint**:

## Return value

## Research
```json
{
 "rva": "0x0445EED0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(point)->hash: attached entity's archetype extension, else the point's type-5 extension, else point +0x18; scripts pass it to GET_NUM_MODELS_IN_POPULATION_SET and spawn from it; exact noun guessed"
}
```
