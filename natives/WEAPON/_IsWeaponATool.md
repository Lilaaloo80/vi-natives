---
ns: WEAPON
confidence: rage.tools estimate low
---
## _IS_WEAPON_A_TOOL

```c
// 0xB83C8C83636098C5
BOOL _IS_WEAPON_A_TOOL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8AF50",
 "calls": 59,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: weapon item tag word +0x8c sign bit. bankheistfinale counts it as its own loadout slot beside longarm, shortarm, melee, 0xFE84 and sublethal; listed with binoculars/camera/fishing rod. Between _IS_WEAPON_A_SHORTARM and _IS_WEAPON_BINOCULARS."
}
```
