---
ns: MISC
confidence: rage.tools iter2-medium
---
## _GET_DEEPLINK_ARG_GUID

```c
// 0xE56563B97106A934
BOOL _GET_DEEPLINK_ARG_GUID(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD13A0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "2/1: same deeplink argument map as _GET_DEEPLINK_ARG_BOOL; 143dfd980 validates hex/-{} text of 32-38 chars and parses it into a 16-byte GUID at *out; returns found. shared.cs tries it in the typed getter chain."
}
```
