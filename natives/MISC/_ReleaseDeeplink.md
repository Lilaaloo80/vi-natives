---
ns: MISC
confidence: rage.tools estimate low
---
## _RELEASE_DEEPLINK

```c
// 0x98CB030ADFD471EF
void _RELEASE_DEEPLINK(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD5C30",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: frees the current 0x28-byte record of singleton 147bb4f18, clears its +0x10 flag (read by _IS_AWAITING_DEEPLINK) when the bool is set, promotes the pending record; scripts call (1) after _IS_PENDING_DEEPLINK. Noun from those peers."
}
```
