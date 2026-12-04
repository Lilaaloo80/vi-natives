---
ns: PED
aliases: ["_GET_PED_DEFENSE_FOR_BODY_PART", "_GET_PED_DEFAULT_MINIMUM_RANGE"]
confidence: rage.tools iter2-medium
---
## _GET_PED_DEFAULT_ARMOUR_ON_BODY_PART

```c
// 0x5F561C8939A0B416
float _GET_PED_DEFAULT_ARMOUR_ON_BODY_PART(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCC3B0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(ped, part)->float: ped health-config entries (table 0x147BDCFE8) of type==part give the float 0x45B7 applies as part armour max; -1.0 default. shared.cs uses it as the no-armortorso twin of GET_PED_LASSO_HOGTIE_FLAG vs _GET_PED_ARMOUR_ON_BODY_PART."
}
```
