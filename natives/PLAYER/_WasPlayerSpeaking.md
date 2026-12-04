---
ns: PLAYER
confidence: rage.tools iter2-stub
---
## _WAS_PLAYER_SPEAKING

```c
// 0x0550D1281090D5CA
BOOL _WAS_PLAYER_SPEAKING(Player p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A971F0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Stub: handler writes 0 and ignores the argument. Only caller tests it after _IS_SWITCH_PARTNER_ACTIVE and before IS_ANY_SPEECH_PLAYING on the partner. Window VEHICLE_WAYPOINT_PLAYBACK_*..WAYPOINT_PLAYBACK_GET_IS_AIMING."
}
```
