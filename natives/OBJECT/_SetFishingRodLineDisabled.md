---
ns: OBJECT
aliases: ["_SET_FISHING_LINE_DISABLED"]
confidence: rage.tools iter1-medium
---
## _SET_FISHING_ROD_LINE_DISABLED

```c
// 0x778A1EDA835E6355
void _SET_FISHING_ROD_LINE_DISABLED(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F550",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8F550 (3/0): resolves Object or Ped weapon via 0x144a98e00, finds fishing-rod ext 0xF8C4FCF4 (shared with _SET_FISHING_BAIT/_TENSION/_STATE_FLAGS), sets +0x28 bit 13=bool. hangoutpartnerkeyscookout cleanup sets 1 on stored rods; sits before _LINE_TENSION."
}
```
