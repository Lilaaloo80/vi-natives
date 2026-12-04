---
ns: PED
aliases: ["IS_INTERIOR_SCENE"]
confidence: rage.tools estimate low
---
## _IS_INVESTIGATING

```c
// 0xAF04EFE13F20E9E6
BOOL _IS_INVESTIGATING(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8BE50",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: law/witness ped component 0x4c +0x18 bit 4, the activity bit 14116a9e0 sets (stamps +0x130 time) when _MAKE_PED_REPORT_CRIME runs without its flag; drug lab acts only when neither tagged ped has it. IS_INTERIOR_READY<x<IS_ITEMSET_VALID."
}
```
