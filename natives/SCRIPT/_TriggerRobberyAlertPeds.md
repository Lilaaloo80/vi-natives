---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _TRIGGER_ROBBERY_ALERT_PEDS

```c
// 0x7D3B78487CB9A23B
void _TRIGGER_ROBBERY_ALERT_PEDS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0446A640",
 "calls": 52,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Job 14446aeb0: site by hash in DAT_14ab76980, sets site state to 2 (twin _TRIGGER_ROBBERY_CALM_PEDS sets 1), then 142dfe7c0(site,ped) for each listed ped or every site entity; robbery scripts pass [PLAYER_PED_ID]. lo_only window."
}
```
