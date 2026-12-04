---
ns: HUD
aliases: ["CLOSE_PATROL_ROUTE"]
confidence: rage.tools r1-high
---
## _CLOSE_LIST_MENU

```c
// 0x147BAA06E0592E15
void _CLOSE_LIST_MENU();
```

## Research
```json
{
 "rva": "0x044BD8F0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Demoted CLOSE_PATROL_ROUTE: pushes a no-arg cmd (vtable 146197db0) on the list-menu queue; shared list-menu Method_6 calls it to close what Method_4 opened with _OPEN_LIST_MENU_AT_COORDS, then unregisters page cb 0x26B62001. No patrol code."
}
```
