---
ns: STATS
aliases: ["_STAT_GOLF_HOLE_IN_ONE"]
confidence: rage.tools estimate low
---
## _STAT_GOLF_ROUND_COMPLETE

```c
// 0x488C21F73A69C576
void _STAT_GOLF_ROUND_COMPLETE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04463850",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: posts golf message 0xb9 (course hash: dinogolf/0x26456FD0/0xFA872B31) only when every hole's completed bit is set; distinct from ROUND_ENDED (0xb8, cleanup). Window HOLE_COMPLETE<x<_STAT_GOLF_ROUND_ENDED forbids COURSE"
}
```
