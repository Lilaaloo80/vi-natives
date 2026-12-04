---
ns: STATS
confidence: rage.tools estimate low
---
## _PASS_STAT_EVENT

```c
// 0x76FBA45596FE5776
void _PASS_STAT_EVENT();
```

## Research
```json
{
 "rva": "0x04460AB0",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: allocates a fixed metric message from pool 0x148568a78 and posts it through the telemetry queue (gated by flag 0x1485687c0 shared with _STAT_MISSION_START); called at the end of two shared.cs flows. Window OVERRIDE_LODSCALE..PED_HAS_USE_SCENARIO_TASK."
}
```
