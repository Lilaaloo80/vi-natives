---
ns: SCRIPT
aliases: ["_UI_PROMPT_RESET_CACHE"]
confidence: rage.tools iter2-medium
---
## _RESET_GLOBAL_SAVE_DATA_REGISTRATIONS

```c
// 0x27700F1680C9B2A3
void _RESET_GLOBAL_SAVE_DATA_REGISTRATIONS();
```

## Research
```json
{
 "rva": "0x0450B690",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Clears global save-data registry 147bc4720 (entries freed, +0x38 = 0) and frees the category-0x10 callback list 147bc4798 that _REGISTER_GLOBAL_SAVE_DATA/_REGISTER_SAVE_DATA_CALLBACK fill; shared calls it after _RESET_SAVE_DATA_REGISTRATIONS."
}
```
