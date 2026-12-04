---
ns: MISC
aliases: ["_TELEMETRY_CHANGE_LOADOUT"]
confidence: rage.tools iter2-medium
---
## _TELEMETRY_CHANGE_OUTFIT

```c
// 0x07B8F9CD43E93C89
void _TELEMETRY_CHANGE_OUTFIT(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CA9F0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(Guid) walks the player ped's worn parts into the appearance metric 0xD6213FB8 via 142635730 (twin of 0xEF80 'wardrobe'); scripts call it with Guid.Empty after applying outfit elements/kits; must sort before _TELEMETRY_CHAPTER_COMPLETE"
}
```
