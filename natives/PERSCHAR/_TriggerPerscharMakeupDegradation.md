---
ns: PERSCHAR
aliases: ["_TRIGGER_PERSCHAR_STATE"]
confidence: rage.tools iter2-medium
---
## _TRIGGER_PERSCHAR_MAKEUP_DEGRADATION

```c
// 0xB21EAEECFFE1B337
void _TRIGGER_PERSCHAR_MAKEUP_DEGRADATION(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E92970",
 "calls": 14,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Finds the perschar by hash, its outfit kit of category 0xA9B16C2E (decoded MakeupDegradation); only if level exceeds the current one swaps in that level's kit, stores it with a timestamp and refreshes. Scripts pass player_lucia 0/4."
}
```
