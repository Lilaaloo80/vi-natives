---
ns: PED
aliases: ["_IS_PED_INCAPACITATED"]
confidence: rage.tools iter1-official
---
## IS_PED_INCAPACITATED

```c
// 0x2BFDD4D201674F42
BOOL IS_PED_INCAPACITATED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD4730",
 "calls": 15,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Official RDR2 PED::IS_PED_INCAPACITATED (2/1). 0x03CD4730->0x143ce1050 resolves Ped, reads bit 4 at +0x41 via 0x145451d80 (shared with _TAG_GET_INCAPACITATED_PED_COUNT_IN_LIST); scripts pair with IS_PED_DEAD_OR_DYING/FATALLY_INJURED/WAS_PED_KNOCKED_OUT; fits sort window."
}
```
