---
ns: PERSCHAR
aliases: ["_PAUSE_PERSISTENT_CHARACTER_SPAWNING"]
confidence: rage.tools iter2-medium
---
## _PAUSE_ALL_PERSCHAR_SPAWNING

```c
// 0xF1F46645103A3998
void _PAUSE_ALL_PERSCHAR_SPAWNING();
```

## Research
```json
{
 "rva": "0x04BD2BA0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Sets byte +0x10 of the perschar manager 0x14a9ec8e8 to 1; _ALLOW_PERSCHAR_GLOBAL_SPAWNING clears it. bankheistfinale calls it before despawning itemset perschars. Sorts OverridePerschar..<x<PausePerscharByHash."
}
```
