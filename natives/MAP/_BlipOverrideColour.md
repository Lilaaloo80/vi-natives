---
ns: MAP
confidence: rage.tools estimate low
---
## _BLIP_OVERRIDE_COLOUR

```c
// 0xB8122E322D15FD34
BOOL _BLIP_OVERRIDE_COLOUR(Blip p0, BOOL p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044BC410",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: blip modifier override block (as _BLIP_OVERRIDE_POSITION +0x80) writes {enabled,int} at +0xa0 or clears it; returns blip found. native.cs set/clear wrappers; scripts (blip,1,0) after sprite/style. Property guessed."
}
```
