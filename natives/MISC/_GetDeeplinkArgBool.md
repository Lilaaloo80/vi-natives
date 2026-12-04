---
ns: MISC
confidence: rage.tools iter2-medium
---
## _GET_DEEPLINK_ARG_BOOL

```c
// 0x9887ABBBBA8F8913
BOOL _GET_DEEPLINK_ARG_BOOL(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD1340",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "2/1: if the pending deeplink record (singleton 14154c9a0 +0) holds key argName, lower-cases its text and maps true/yes/1 vs false/no/0 into *out; returns found. First of 4 typed getters BOOL<GUID<HASH<INT; GetDay..<GetDe..<GetDi.. window."
}
```
