---
ns: ENTITY
aliases: ["_SET_POPULATION_TYPE_FOR_ENTITY", "_SET_PURPOSE_HASH_FOR_ENTITY"]
confidence: rage.tools estimate low
---
## _SET_PROMPT_CHARACTER_HASH_FOR_ENTITY

```c
// 0xB565357909C05D62
void _SET_PROMPT_CHARACTER_HASH_FOR_ENTITY(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E91340",
 "calls": 1043,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: creates entity component 0x32 on demand, stores hash at +0x20. Hash picked per content+gender (\"law\",idx,IS_PED_MALE); same hash fed to interaction-group char/dialogue natives. Noun guessed; > _SET_PROGRAM_GUID, < SET_RAIN"
}
```
