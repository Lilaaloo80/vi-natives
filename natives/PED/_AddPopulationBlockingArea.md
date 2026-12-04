---
ns: PED
aliases: ["ADD_SCENARIO_BLOCKING_AREA"]
confidence: rage.tools estimate low
---
## _ADD_POPULATION_BLOCKING_AREA

```c
// 0xA9B6118CA4C44E16
int _ADD_POPULATION_BLOCKING_AREA(Any p0, Any p1, Any p2, Any p3, Any p4, Any p5, Any p6, Any p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Return value

## Research
```json
{
 "rva": "0x04BC6630",
 "calls": 24,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "LOW: demoted official. 8-cell volume struct to a manager capped at 16, returns slot or -1; no scenario code; scripts call it beside DELETE_ALL_TRAINS/perschar spawn pauses. S broke AddPedTrait<x<AddRelationshipGroup; Po fits."
}
```
