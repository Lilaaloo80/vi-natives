---
ns: AUDIO
aliases: ["_IS_RADIO_SCRIPT_OVERRIDE_ACTIVE"]
confidence: rage.tools estimate low
---
## _IS_SCRIPTED_CAR_RADIO_OVERRIDE_ACTIVE

```c
// 0x621221D12B11A7C3
BOOL _IS_SCRIPTED_CAR_RADIO_OVERRIDE_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04BF6800",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns byte +0x1000 of the radio manager 14ab5cdf8 (only reader among natives). ecogroupfinale pushes an entity radio override (0x334F) on the player's vehicle only when false. Must sort before _IS_SCRIPTED_CONVERSATION_CREATED."
}
```
