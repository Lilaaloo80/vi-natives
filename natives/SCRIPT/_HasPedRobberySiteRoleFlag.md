---
ns: SCRIPT
aliases: ["_HAS_PED_ROBBERY_SITE_STATE_FLAG"]
confidence: rage.tools iter2-medium
---
## _HAS_PED_ROBBERY_SITE_ROLE_FLAG

```c
// 0xAE5032B6D67DF055
BOOL _HAS_PED_ROBBERY_SITE_ROLE_FLAG(Ped p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044697B0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "1420f2ea0: site in robbery table 14ab76980, ped entry in site +0xf0/+0xf8 (1406e5ea0), entry +0x18 & mask: the one-site form of _HAS_PED_ROBBERY_SITE_ROLE_FLAG_ANY_SITE; the shorter name sorts right after it"
}
```
