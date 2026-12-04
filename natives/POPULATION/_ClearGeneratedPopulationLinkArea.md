---
ns: POPULATION
aliases: ["_CLEAR_GENERATED_POPULATION_MODEL_IN_SCRIPT_AREA"]
confidence: rage.tools estimate low
---
## _CLEAR_GENERATED_POPULATION_LINK_AREA

```c
// 0x96C6E47F52783B96
void _CLEAR_GENERATED_POPULATION_LINK_AREA(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445C990",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: resolves area 1, its ext 0x37 (the one _GET_CONTENT_AREA_ENTITY reads) and appends area 2 to its id list if absent; shared.cs links an entity-bounds box area into a preset sphere area. Not a model hash. Window CLEAR_FOCUS..CLEAR_HD_AREA"
}
```
