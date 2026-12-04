---
ns: SCRIPT
aliases: ["_ACKNOWLEDGE_STATE_CHANGES_ALL"]
confidence: rage.tools iter2-medium
---
## _ACKNOWLEDGE_SAVE_DATA_REGISTERED

```c
// 0x503AFB4257B7612A
void _ACKNOWLEDGE_SAVE_DATA_REGISTERED();
```

## Research
```json
{
 "rva": "0x044FBA40",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Sets +0x38 on every child save-data registry in 147bc4780 (the list _RESET_SAVE_DATA_REGISTRATIONS clears) and clears 149df77c8; shared.cs calls it right after re-registering and _REGISTER_SAVE_DATA_CALLBACK(cb,7)."
}
```
