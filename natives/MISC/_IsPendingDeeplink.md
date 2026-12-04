---
ns: MISC
aliases: ["STAT_IS_PLAYER_VEHICLE_ABOVE_OCEAN"]
confidence: rage.tools estimate low
---
## _IS_PENDING_DEEPLINK

```c
// 0xA9D50FC8EDC2D109
BOOL _IS_PENDING_DEEPLINK();
```

## Return value

## Research
```json
{
 "rva": "0x03CD4810",
 "calls": 8,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0/1: returns 14154c980 = deeplink singleton current record non-null (the record every ARG getter and _GET_DEEPLINK_CONTEXT read); shared.cs follows true with _RELEASE_DEEPLINK(1). Window IsPedIncapacitated<X<IsScreenFadedIn, span 3."
}
```
