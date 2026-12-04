---
ns: PED
aliases: ["_WAS_PED_DISTURBED"]
confidence: rage.tools estimate low
---
## _WAS_PED_ALLOCATED_AS_AMBIENT

```c
// 0x705DA09365327E60
BOOL _WAS_PED_ALLOCATED_AS_AMBIENT(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BDCCE0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: returns bit 7 of +0xe46 (bit 55 of flag qword +0xe40) of ped comp 0x25, set by a ped component init routine (0x140cb65c0). One script spares such faction peds from an occluded-ped cleanup. Meaning a guess."
}
```
