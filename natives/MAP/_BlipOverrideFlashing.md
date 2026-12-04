---
ns: MAP
confidence: rage.tools estimate low
---
## _BLIP_OVERRIDE_FLASHING

```c
// 0x432C7F795B63E048
BOOL _BLIP_OVERRIDE_FLASHING(Blip p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044BC470",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: same override block as 0xB812 and _BLIP_OVERRIDE_POSITION; writes {enabled,bool} at +0xa8 or clears it; only native.cs set/clear wrappers call it. Bool property guessed; sorts after 0xB812, before _BLIP_OVERRIDE_POSITION."
}
```
