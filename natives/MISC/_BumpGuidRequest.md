---
ns: MISC
aliases: ["_BROADCAST_SCRIPT_EXIT_BY_GUID"]
confidence: rage.tools estimate low
---
## _BUMP_GUID_REQUEST

```c
// 0x2BAF357063FBEB02
void _BUMP_GUID_REQUEST(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7F3B0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: if guid has a script instance (map 0x14a922d08) sets record +0x51; else a type-1 content record (map 0x14a922c08), unlocked when lock-flagged, is queued in set 0x14a922e20. Called each update returning continue."
}
```
