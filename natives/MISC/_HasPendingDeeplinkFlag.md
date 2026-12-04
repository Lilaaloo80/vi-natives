---
ns: MISC
aliases: ["_HAS_DEEPLINK_PARAM", "_HAS_PENDING_DEEPLINK_PARAM"]
confidence: rage.tools estimate low
---
## _HAS_PENDING_DEEPLINK_FLAG

```c
// 0x2CA5AF396475846F
BOOL _HAS_PENDING_DEEPLINK_FLAG(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD3840",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1: looks argName up in the pending deeplink's argument hash map (0x18-byte entries) and returns true only when the key exists with an empty value, i.e. a bare flag; shared.cs boxes a flag for it before trying the typed ARG getters."
}
```
