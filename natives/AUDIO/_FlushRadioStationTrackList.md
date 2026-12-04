---
ns: AUDIO
aliases: ["_CLEAR_RADIO_STATION_OVERRIDE"]
confidence: rage.tools iter1-medium
---
## _FLUSH_RADIO_STATION_TRACK_LIST

```c
// 0x6EDC1C472F721353
void _FLUSH_RADIO_STATION_TRACK_LIST(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF2B70",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04BF2B70->0x04C0E150 looks up radio station by hash in 0x14AB5CDF8, zeroes +0x5E8..+0x5F4, frees +0x5F8 list and refreshes tracks via 0x001272F0; sits after _CLEAR_DIALOGUE_HISTORY/_EMPTY_ENTITY_GROUP and right before FREEZE_MICROPHONE, so F* not CLEAR_CUSTOM_RADIO*."
}
```
