---
ns: PLAYER
aliases: ["_SET_CAN_PLAYER_START_INTERACTIONS", "_SET_HUD_VIDEO_MODE_ACTIVE"]
confidence: rage.tools estimate low
---
## _SET_IDENTITY_DISCOVERY_FEED_ENABLED

```c
// 0xA9E47CBABF8E33DD
void _SET_IDENTITY_DISCOVERY_FEED_ENABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04506300",
 "calls": 14,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes byte 0x146d318a4, which gates the discovered-character-name notice in _SET_PLAYER_HAS_DISCOVERED_CHARACTER_NAME_SP and which goal context 0x7EAC8271 also toggles; scripts set 0 in sequences, 1 at cleanup, opposite of 0xE517."
}
```
