---
ns: AITRANSPORT
aliases: ["_FREEZE_VEHICLE_AUDIO_CLEAR_FLAGS", "_FREEZE_VEHICLE_CLEAR_ENTRY_OVERRIDE"]
confidence: rage.tools estimate low
---
## _FULLY_OPEN_TRANSPORT_USAGE

```c
// 0xF71B58FBDB6F515E
void _FULLY_OPEN_TRANSPORT_USAGE(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF2C60",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: twin of 0x29BC on the same +0xF38 transport record: zeroes the short at +0 and frees the record when empty; called after _SET_PLAYER_ENTER_TRANSPORT_SEAT_PREFERENCE. +0 as usage flags is a guess from RDR2's transport layout."
}
```
