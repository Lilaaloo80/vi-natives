---
ns: PLAYER
aliases: ["_ADD_ENTITY_TO_SCRIPT_SET", "_ADD_ENTITY_TO_INTERACTION_GROUP"]
confidence: rage.tools r1-high
---
## _ADD_ENTITY_TO_WORLD_TRIGGER

```c
// 0x9280FD4026166EFA
BOOL _ADD_ENTITY_TO_WORLD_TRIGGER(Entity p0, int group);
```

## Parameters
* **p0**:
* **group**:

## Return value

## Research
```json
{
 "rva": "0x044FBD50",
 "calls": 228,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Binary-searches the 0x4C-stride table 0x149e44d98 that _REGISTER_WORLD_TRIGGER_FROM_STRUCT fills (scripts pass its f_60 result); interaction-group registers never touch it. INTERACTION_GROUP->WORLD_TRIGGER; fits window."
}
```
