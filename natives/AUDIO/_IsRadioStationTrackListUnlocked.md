---
ns: AUDIO
aliases: ["_IS_RADIO_STATION_TRACK_LIST_ACTIVE"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_RADIO_STATION_TRACK_LIST_UNLOCKED

```c
// 0xF1FD815062F68265
BOOL _IS_RADIO_STATION_TRACK_LIST_UNLOCKED(Hash radioStation, Hash trackList);
```

## Parameters
* **radioStation**:
* **trackList**:

## Return value

## Research
```json
{
 "rva": "0x04BF66F0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "144c06480: station via radio table, track list hash resolved as game object type 0x11, checked against the station's lists (+0x360/+0x3b8); shares callees with LOCK/UNLOCK_RADIO_STATION_TRACK_LIST; scripts skip setup when true"
}
```
