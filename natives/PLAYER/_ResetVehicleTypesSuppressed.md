---
ns: PLAYER
aliases: ["_RESET_TRANSPORT_FLAG_OVERRIDES"]
confidence: rage.tools iter2-medium
---
## _RESET_VEHICLE_TYPES_SUPPRESSED

```c
// 0x5F097CD78E049BE2
void _RESET_VEHICLE_TYPES_SUPPRESSED();
```

## Research
```json
{
 "rva": "0x04505E30",
 "calls": 7,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "(): zeroes the 160-bit mask 0x149E25670/0x149E25680 that _SET_VEHICLE_TYPES_SUPPRESSED (0x6A98) fills from a hash list ({helicopter, plane}) and clears on empty input. Scripts call it when dropping their override bit."
}
```
