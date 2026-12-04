---
ns: SCRIPT
aliases: ["_RECORD_SCRIPT_HANDLE_VALUE"]
confidence: rage.tools iter2-medium
---
## _RECORD_SCRIPT_INSTANCE_OUTCOME

```c
// 0xB485741871C710D6
void _RECORD_SCRIPT_INSTANCE_OUTCOME(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C9D0",
 "calls": 10,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Instance handle in pool 0x14a922ec8 -> its guid -> same outcome path as 0x0E08 (12/13/14 counters, 142b26fe0 outcome table and cooldowns); gamemodes passes 13/12 on events. SCRIPT_INSTANCE as _REFRESH_SCRIPT_INSTANCE_TIMER."
}
```
