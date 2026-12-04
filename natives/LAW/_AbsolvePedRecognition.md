---
ns: LAW
aliases: ["_ABSOLVE_PED_WITNESS_RECORDS"]
confidence: rage.tools iter2-medium
---
## _ABSOLVE_PED_RECOGNITION

```c
// 0x765EEACC6CBCDD50
void _ABSOLVE_PED_RECOGNITION(Entity p0, Hash p1, Entity p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C041B0",
 "calls": 6,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Under law lock 1492c73e8 walks the ped's law-record map (comp+0x58), faction sub-map, entity filter (null=all), and resets each record's appearance/vehicle snapshot (145ab5180: +0xa8=0, +0x7c=0x1ffff). Twin of 0xA5A3. Sorts after _ABSOLVE_PED_FROM_WITNESSES."
}
```
