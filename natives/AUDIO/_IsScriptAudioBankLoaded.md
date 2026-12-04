---
ns: AUDIO
aliases: ["_IS_SCRIPT_DIALOGUE_BANK_LOADED"]
confidence: rage.tools iter2-medium
---
## _IS_SCRIPT_AUDIO_BANK_LOADED

```c
// 0x49243ABE3D72C715
BOOL _IS_SCRIPT_AUDIO_BANK_LOADED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF6750",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Scans script audio request list 147efe948 (0x28 stride, hash +0x18) that 0x214E registers and 0xFE4F unregisters; returns +0x21 bit0, cleared on register. Scripts register then poll. Sorts after _IS_RADIO_STATION_TRACK_LIST_UNLOCKED."
}
```
