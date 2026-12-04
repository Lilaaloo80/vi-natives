---
ns: STATS
aliases: ["_STATS_TRACKING_CANCEL", "_STATS_ACTIVITY_CANCEL"]
confidence: rage.tools iter2-medium
---
## _STATS_CHALLENGE_CANCEL

```c
// 0x7EE09EF84C7AF587
void _STATS_CHALLENGE_CANCEL();
```

## Research
```json
{
 "rva": "0x044649C0",
 "calls": 6,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "() posts empty stats message (ctor 14332e460, after start/end ctors 3c0/430); 0x9EDAAB12 calls it on cleanup only while the started flag set after _STATS_CHALLENGE_START is still set, then clears it"
}
```
