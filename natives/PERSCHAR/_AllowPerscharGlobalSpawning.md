---
ns: PERSCHAR
aliases: ["_ALLOW_PERSCHAR_MANAGER_UPDATES"]
confidence: rage.tools iter2-medium
---
## _ALLOW_PERSCHAR_GLOBAL_SPAWNING

```c
// 0xE0D39E36D16A8557
void _ALLOW_PERSCHAR_GLOBAL_SPAWNING();
```

## Research
```json
{
 "rva": "0x04BC6760",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "no args: clears byte +0x10 of the perschar manager 14a9ec8e8 that _PAUSE_ALL_PERSCHAR_SPAWNING sets; bankheistfinale calls it after _ALLOW_PERSCHAR_SPAWN loop; window ALLOW_PERSCHAR_AMBIENT_CONTROL..ALLOW_PERSCHAR_SPAWN"
}
```
