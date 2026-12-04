---
ns: STATS
aliases: ["SYNC_ALL_STATES"]
confidence: rage.tools estimate low
---
## _STOP_STAT_TRACKING

```c
// 0xF6859C24D3C8B80B
void _STOP_STAT_TRACKING();
```

## Research
```json
{
 "rva": "0x04464F10",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: posts an empty message (vtable 14332e8f0) to the stats queue 0x148568a78; only three switch-opportunity scripts call it, from their cleanup override Method_52; sits _STOP_ROAD_TRAFFIC.. < x < _STROLL_IN_AREA."
}
```
