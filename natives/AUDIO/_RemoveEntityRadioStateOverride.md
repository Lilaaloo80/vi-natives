---
ns: AUDIO
aliases: ["_REMOVE_ENTITY_RADIO_STATION_OVERRIDE"]
confidence: rage.tools iter2-medium
---
## _REMOVE_ENTITY_RADIO_STATE_OVERRIDE

```c
// 0x4ED9D3B85094E07B
BOOL _REMOVE_ENTITY_RADIO_STATE_OVERRIDE(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF7E10",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Removes this script's entry (stride 0x14, count +0x2c) from the emitter's +0x28 on/off stack, the stack _TURN_ENTITY_RADIO_ON/OFF push (140896940); shops call it on a vehicle just before _REMOVE_ENTITY_RADIO_OVERRIDE. Not the station slot."
}
```
