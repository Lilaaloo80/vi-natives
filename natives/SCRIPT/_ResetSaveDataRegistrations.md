---
ns: SCRIPT
aliases: ["_UI_PROMPT_RESET_FILTERS"]
confidence: rage.tools iter2-medium
---
## _RESET_SAVE_DATA_REGISTRATIONS

```c
// 0x85A10BF3EBDBDE7A
void _RESET_SAVE_DATA_REGISTRATIONS();
```

## Research
```json
{
 "rva": "0x0450B6D0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Clears every child save-data registry in 147bc4780 (same reset helper as the global one) and frees the non-global callback list 147bc4788; shared.cs calls it under a tunable before re-registering, and before 0x2770."
}
```
