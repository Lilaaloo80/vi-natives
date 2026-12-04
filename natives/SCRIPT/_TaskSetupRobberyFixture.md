---
ns: SCRIPT
aliases: ["_TASK_GET_ENTITY_ANCHOR_TRANSFORM"]
confidence: rage.tools estimate low
---
## _TASK_SETUP_ROBBERY_FIXTURE

```c
// 0xC4D79D4D2E1E1788
BOOL _TASK_SETUP_ROBBERY_FIXTURE(Entity p0, Hash p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04468A40",
 "calls": 7,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: resolves entity, binds fixture ext of type (0 = archetype default, 142dffcc0/142dffd60), writes pos/rot/state to out+8; gunnut/motelsteal call before _GET_ENTITY_ROBBERY_INFO. Target < TaskSetScenarioPointFlag broke order; now < TerminatePed."
}
```
