---
ns: AUDIO
aliases: ["_SET_PLAYER_FOCUS_ENTITY_DISTANCES", "_SET_PLAYER_AUDIO_FOLLOWER_ENTITY"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_FOLLOWER_AUDIO_ENTITY

```c
// 0xC52CF6E8C7F5D1CA
void _SET_PLAYER_FOLLOWER_AUDIO_ENTITY(Entity p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF9130",
 "calls": 6,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: ped/vehicle/object only; local player component +0x1070 gets (entity,f1,f2) and the script audio slot +0x100 holds the entity. Scripts pass a new group member with 15.0,14.5. Must sort after SetPlayerEnterTransportSeatPreference."
}
```
