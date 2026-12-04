---
ns: GRAPHICS
aliases: ["_ADD_LIGHT_SAMPLE"]
confidence: rage.tools estimate low
---
## _ADD_MANAGED_LIGHT

```c
// 0x11368BCD95E31E73
int _ADD_MANAGED_LIGHT();
```

## Return value

## Research
```json
{
 "rva": "0x044FBE80",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: reuses a free (+0x7F) 0x90-byte record or appends one in light manager 0x14a02d000, returns its index; _REMOVE_MANAGED_LIGHT frees the same records. Renamed to share that noun; local order break with AddInteraction* stays."
}
```
