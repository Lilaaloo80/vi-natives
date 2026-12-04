---
ns: MISC
aliases: ["_IS_SCRIPTED_LOCATION_ACTIVE"]
confidence: rage.tools iter2-medium
---
## _IS_UNSEEN_CONTENT_LOCATION

```c
// 0xD9CB15D99D119658
BOOL _IS_UNSEEN_CONTENT_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8C600",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Content-location state flag 6 (bit 0x40 of +0x10; recurses set/group members via 0x1498f80b8). Scripts set flag 6 when discovered, clear it on UI view; gamemodes shows it as an item badge. Must sort after IS_STUNT_JUMP_IN_PROGRESS."
}
```
