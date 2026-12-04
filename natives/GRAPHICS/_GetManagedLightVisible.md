---
ns: GRAPHICS
aliases: ["_GET_LIGHT_VISIBLE"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_VISIBLE

```c
// 0x9C19A5E2E977D6C3
BOOL _GET_MANAGED_LIGHT_VISIBLE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045005D0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Light record byte +0x40, the field _SET_LIGHT_VISIBLE writes (dirty +0x81); gamemodes shows it as a toggle, true when no light selected. Sorts TYPE < x < _GET_MINIGAME_ACTION_PROGRESS."
}
```
