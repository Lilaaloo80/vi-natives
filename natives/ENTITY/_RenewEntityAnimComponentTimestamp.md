---
ns: ENTITY
aliases: ["_RESET_ENTITY_TRIGGER_STATE", "_FORCE_ENTITY_ANIM_COMPONENT_UPDATE"]
confidence: rage.tools estimate low
---
## _RENEW_ENTITY_ANIM_COMPONENT_TIMESTAMP

```c
// 0x624ADDE2767A798D
void _RENEW_ENTITY_ANIM_COMPONENT_TIMESTAMP(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C1B2C0",
 "calls": 25,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: stamps +0x42c of the entity component (as HAS_ANIM_EVENT_FIRED) with game time and sends message 0x10 to each flagged slot. Called after outfit swaps and before anim scenes. Sits in the LAW run, so name must fall Register..Report; FORCE broke it."
}
```
