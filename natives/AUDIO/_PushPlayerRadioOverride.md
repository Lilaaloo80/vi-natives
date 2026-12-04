---
ns: AUDIO
aliases: ["_PUSH_RADIO_OVERRIDE_FOR_FRONTEND"]
confidence: rage.tools iter2-medium
---
## _PUSH_PLAYER_RADIO_OVERRIDE

```c
// 0x9D27516D9F8BE4F7
BOOL _PUSH_PLAYER_RADIO_OVERRIDE(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF7570",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Same emitter getter as _TURN_PLAYER_RADIO_ON/OFF (local player emitter if active +0x3D7, else the player's vehicle radio), then applies the radio settings struct via 1414e4fc0; one script call with f_1C=2. PushLocalPlayer<x<QueueLawReportCrime."
}
```
