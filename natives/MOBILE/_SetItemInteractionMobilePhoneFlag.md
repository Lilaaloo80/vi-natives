---
ns: MOBILE
aliases: ["_SET_PED_TASK_ITEM_FLAG", "_SET_PED_ITEM_INTERACTION_DISABLED"]
confidence: rage.tools iter1-medium
---
## _SET_ITEM_INTERACTION_MOBILE_PHONE_FLAG

```c
// 0x255D8C0D2A8AA6A7
void _SET_ITEM_INTERACTION_MOBILE_PHONE_FLAG(Ped p0, BOOL toggle);
```

## Parameters
* **p0**:
* **toggle**:

## Research
```json
{
 "rva": "0x04C16D20",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04C16D20/0x04C1A4A0: resolves ped, gets item-interaction task (0x140d6b730), gates on mobile-phone check (0x1452fec40, shared w/ 0x04C1xxxx MOBILE natives), sets bit 24 of +0x500. clubvideo.cs toggles w/ config flags. Renamed into SET_FORCE..SET_NETWORK window."
}
```
