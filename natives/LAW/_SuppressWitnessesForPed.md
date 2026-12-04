---
ns: LAW
aliases: ["_ENABLE_DISPATCH_LAW_2"]
confidence: rage.tools iter1-medium
---
## _SUPPRESS_WITNESSES_FOR_PED

```c
// 0xB59B3DEC8EFBB72B
void _SUPPRESS_WITNESSES_FOR_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E92890",
 "calls": 46,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03E92890->0x03E94DC0 resolves ped and sets bit 25 of ped law component +0x10 flags (46 calls on player/companions with _BLOCK_FACTION_FOR_ENTITY & bits 22-24). Sorts after _SUPPRESS_WITNESS_REPORTS_FOR_PED (0x03E92830) in SUPPRESS_CRIME_THIS_FRAME..UNPIN_INTERIOR. [RDR2 same native: _ENABLE_DISPATCH_LAW_2] [RDR2 same"
}
```
