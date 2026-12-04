---
ns: MISC
confidence: rage.tools estimate low
---
## _MARK_CONTENT_LOCATION_GROUP_FLAG

```c
// 0x46CAAF7F04EBA75E
void _MARK_CONTENT_LOCATION_GROUP_FLAG(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD4C80",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: walks the 0x70-byte rows at 0x149e250a8 (beside the content-location manager), matches the name hash via *(+0x38) and sets bit flag of the mask +0x50. Set twin of 0xAE2A; coastguardstealhelis marks 1,4,3,6 of 0xE8E19F36. Noun guessed."
}
```
