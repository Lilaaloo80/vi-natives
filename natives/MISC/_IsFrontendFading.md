---
ns: MISC
aliases: ["IS_JAPANESE_VERSION"]
confidence: rage.tools estimate low
---
## _IS_FRONTEND_FADING

```c
// 0x128B4AF1E366DE4D
BOOL _IS_FRONTEND_FADING();
```

## Return value

## Research
```json
{
 "rva": "0x03E8BCB0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: handler returns constant 0 (0/1 cells). IS_JAPANESE_VERSION is not hash-proven and IsJ breaks IsBullet..IsIncident; script ORs it with IS_SCREEN_FADED_IN/FADING_IN, so a stubbed fade query (GTA V MISC name) that fits the window."
}
```
