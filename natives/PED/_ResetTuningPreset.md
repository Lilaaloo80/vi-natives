---
ns: PED
confidence: rage.tools iter1-medium
---
## _RESET_TUNING_PRESET

```c
// 0xFE4BBB412D32DD2E
void _RESET_TUNING_PRESET();
```

## Research
```json
{
 "rva": "0x04BD5480",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x04BD5480->FUN_141d6c090 resets global 0x146dd5860 to default 0x88-byte record 0x14a9e8a40, undoing 0xB51AA43C1C6F19CA (sorted table 0x14a9e8a30 lookup); cleanup calls in clublaunchparty/moteldrivetotown/0x1B8BD131. Not RESET_AI_WEAPON_DAMAGE_MODIFIER."
}
```
