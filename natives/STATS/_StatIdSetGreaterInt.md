---
ns: STATS
aliases: ["STAT_ID_SET_HASH", "_STAT_ID_SET_GXT_LABEL"]
confidence: rage.tools iter1-medium
---
## _STAT_ID_SET_GREATER_INT

```c
// 0xFE12A1B36E5B0A71
void _STAT_ID_SET_GREATER_INT(Any* statId, Hash label);
```

## Parameters
* **statId**:
* **label**:

## Research
```json
{
 "rva": "0x04464060",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04464060->0x0447c690->0x14332fbc0 validates statId and calls stats service vfunc +0x98(statId,int,1) returning void (unlike BOOL RDR3 STAT_ID_SET_GXT_LABEL). arcadegamesurvivor/hunter pass ('kills','streak')/('kills',0x332C551B) read via STAT_ID_GET_INT; sorts Float..Int."
}
```
