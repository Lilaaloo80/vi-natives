---
ns: PLAYER
aliases: ["_PERMANENTLY_DISABLE_PROTAGONIST_MODE"]
confidence: rage.tools iter2-medium
---
## _PERMANENTLY_SUPPRESS_PROTAGONIST_RELATIONSHIP

```c
// 0x5D4685E6C5EFEE4F
void _PERMANENTLY_SUPPRESS_PROTAGONIST_RELATIONSHIP();
```

## Research
```json
{
 "rva": "0x04504390",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "One-shot: player manager 0x14a94b7a8 byte +0x190=1 (read by _IS_PROTAGONIST_RELATIONSHIP_LEVEL_SUPPRESSED), zeroes value +0x17c, +0x184 and level +0x194, posts relationship event 0x9DF7C658; called before _LOCK_PROTAGONIST_SWITCH at confrontations."
}
```
