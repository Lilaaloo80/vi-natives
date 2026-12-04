---
ns: PERSCHAR
aliases: ["_REGISTER_PERSCHAR_ADDED_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _REGISTER_PERSCHAR_OUTFIT_CHANGED_CALLBACK

```c
// 0x01668BE528FB3042
void _REGISTER_PERSCHAR_OUTFIT_CHANGED_CALLBACK(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E8EBD0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Appends a script delegate to perschar-table list 0x1478aba20, fired when a perschar's outfit hash changes (dispatch compares new vs stored outfit). Callbacks get (perschar hash, outfit hash) and query _GET_ACTIVE_PERSCHAR_OUTFIT_HASH."
}
```
