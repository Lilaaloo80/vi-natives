---
ns: STATS
aliases: ["_DESTROY_ALL_QUEUED_ITEMS"]
confidence: rage.tools estimate low
---
## _DELIVER_STATS_SERVICE_EVENT

```c
// 0xF59D5BEF7D6BF7CB
void _DELIVER_STATS_SERVICE_EVENT();
```

## Research
```json
{
 "rva": "0x0445D280",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: takes one slot of stats message pool 148568a78, constructs it (14332e550) and queues it on stats service 14a922f98 (+0x1400, count +0x2008<0x100) when tracking byte 1485687c0 or the message allows, else destroys it; one story000 call"
}
```
