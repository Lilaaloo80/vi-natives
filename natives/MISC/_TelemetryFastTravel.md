---
ns: MISC
aliases: ["TELEMETRY_FAST_TRAVEL"]
confidence: rage.tools iter1-high
---
## _TELEMETRY_FAST_TRAVEL

```c
// 0x316D9E331851B805
void _TELEMETRY_FAST_TRAVEL(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CAD90",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x044CAD90->FUN_1444d4850->SharedBy9_TelemetryMoveSetMode(0,0,reason,0,0) ends current move telemetry segment; story000.cs passes (Hash('fasttravel'), Hash('stop')/0xBE280E1F/0) in 5/6 calls; matches RDR3 community _TELEMETRY_FAST_TRAVEL; sorts before _TELEMETRY_FLAG_SET."
}
```
