---
ns: SCRIPT
aliases: ["_0x05E7E4A941827EB3", "_BG_RELOAD_SCRIPTS"]
confidence: rage.tools iter1-high
---
## _BG_RELOAD_ALL_BACKGROUND_SCRIPTS

```c
// 0x05E7E4A941827EB3
void _BG_RELOAD_ALL_BACKGROUND_SCRIPTS();
```

## Research
```json
{
 "rva": "0x04BF2550",
 "calls": 0,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04BF2550->0x04C0E6A0 (0/0 cells) shuts down current BG script set on manager 0x14AAE3B18, marks pending and issues reload request; exact match to RDR3 SCRIPT::_BG_RELOAD_ALL_BACKGROUND_SCRIPTS in span-1 window (BG_IS_EXITFLAG_SET..BG_SET_EXITFLAG_RESPONSE)."
}
```
