---
ns: STATS
aliases: ["_STAT_OBJECTIVE_COMPLETE", "_STAT_RECORD_OBJECTIVE_PROGRESS"]
confidence: rage.tools iter2-medium
---
## _STAT_OBJECTIVE_PROGRESS

```c
// 0xD247C0815238CA93
void _STAT_OBJECTIVE_PROGRESS(Hash p0, BOOL p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04464380",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Maps hash via registry 0x54f9a1be (140ca3670), posts (id,byte,int) via 143330630; syntheticslab (ao_deal_t_synth,1,0) per deal step, gamemodes objective id; twin of 0xB348; sorts MissionStop..Partner."
}
```
