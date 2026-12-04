---
ns: PLAYER
aliases: ["_CLEAR_PLAYER_ACTION_TYPE_ENTRY", "_CLEAR_ALLOWED_PLAYER_ACTION_VERB"]
confidence: rage.tools iter2-medium
---
## _CLEAR_ALLOW_PLAYER_ACTION_VERB

```c
// 0x110A18B434463D0D
void _CLEAR_ALLOW_PLAYER_ACTION_VERB(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD040",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Removes the hash from map 0x14a9b3e18+0x7C98 that _SET_ALLOW_PLAYER_ACTION_VERB inserts into; clear twin keeps the setter's noun. Scripts pass 0x705A67CF when a hangout ends. Sorts after _CLEAR_ALL_*, before _CLEAR_AMBIENT_*."
}
```
