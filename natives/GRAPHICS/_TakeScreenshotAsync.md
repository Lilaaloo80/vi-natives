---
ns: GRAPHICS
aliases: ["_TAG_UPDATE_PENDING_JOBS", "_TAG_WATCH_START"]
confidence: rage.tools iter1-medium
---
## _TAKE_SCREENSHOT_ASYNC

```c
// 0xEC0416C84F509BFF
void _TAKE_SCREENSHOT_ASYNC();
```

## Research
```json
{
 "rva": "0x044688B0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x044688B0->0x0446d820: starts platform async screenshot op on 0x147453b90+0x28 (142213a50/142213b10), invoking callback on failure; gamemodes.cs:304000 calls after shutter sound in photomode (callback logs Hash(\"photomode\")). Not TERMINATE_THIS_THREAD."
}
```
