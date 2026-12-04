---
ns: PLAYER
aliases: ["_LOCK_PROTAGONIST_SWITCH"]
confidence: rage.tools iter2-high
---
## _LOCK_PROTAGONIST_RELATIONSHIP_LEVEL

```c
// 0x792FBBF0DA35D0F9
void _LOCK_PROTAGONIST_RELATIONSHIP_LEVEL();
```

## Research
```json
{
 "rva": "0x04503E60",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Sets player manager +0x191 once (the byte _IS_PROTAGONIST_RELATIONSHIP_LEVEL_LOCKED reads) and posts event 0x83E5B5BF = 'relationshiplocked'; called after 0x5D46 at confrontation ends. Window LOAD_SCRIPT_MODULE..MARK_DISCOVERABLE"
}
```
