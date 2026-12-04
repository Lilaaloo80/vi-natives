---
ns: UIEVENTS
aliases: ["_REQUEST_UI_VIDEO"]
confidence: rage.tools iter2-medium
---
## _EVENTS_UI_LOAD_ASSET

```c
// 0x1F7F71FFDCAB856A
BOOL _EVENTS_UI_LOAD_ASSET(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044CC620",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "UI asset manager 1422d3380 (shared only with _UI_IS_ASSET_READY/0xD4B7): finds or creates the hash entry, adds the calling thread's ref, true unless the hash is invalid; scripts then poll 0x9083 and release with 0xD4B7. Window forces EventsUiIs<x<EventsUiN."
}
```
