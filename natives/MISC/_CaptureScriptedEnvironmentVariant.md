---
ns: MISC
aliases: ["_CHECK_AND_RESERVE_ID"]
confidence: rage.tools iter2-medium
---
## _CAPTURE_SCRIPTED_ENVIRONMENT_VARIANT

```c
// 0x7F5ACEFFA35F1771
int _CAPTURE_SCRIPTED_ENVIRONMENT_VARIANT();
```

## Return value

## Research
```json
{
 "rva": "0x03E82DA0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Script's env-preset entry: 143348720 picks the sub-preset whose clock range holds the time (default +4), stores and returns it (+0x10). Scripts store it under key 0xD79087A1 once and restore it via 0xAD8A. Order CAPTURE_PLAYER_POSITION<x<CHECK_.."
}
```
