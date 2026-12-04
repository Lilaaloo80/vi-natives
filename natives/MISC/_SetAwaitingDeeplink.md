---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_AWAITING_DEEPLINK

```c
// 0x808588301E24E772
void _SET_AWAITING_DEEPLINK(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD63F0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 1/0: writes the bool to byte singleton+0x10, the flag _IS_AWAITING_DEEPLINK reads and _RELEASE_DEEPLINK clears; scripts call it with false only when _IS_AWAITING_DEEPLINK is true. Sorts after _SET_ACTIVE_CONTENT_LOCATION."
}
```
