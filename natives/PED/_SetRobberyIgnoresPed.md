---
ns: PED
aliases: ["_SET_RESPONDS_TO_EVENTS"]
confidence: rage.tools estimate low
---
## _SET_ROBBERY_IGNORES_PED

```c
// 0x0309AB028BDB9FDC
void _SET_ROBBERY_IGNORES_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDB560",
 "calls": 79,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: robbery ped component 0x3a (shared with _TOGGLE_ROBBERY_EVENTS_FOR_SCRIPT), created on true, bool +0x220. Heist scripts set 1 after _SET_PED_ROLE(ped,2) for crew, 0 when making a hostage; hidden peds get 1. _SET_RELATIONSHIP_*<x<SET_SCENARIO_*."
}
```
