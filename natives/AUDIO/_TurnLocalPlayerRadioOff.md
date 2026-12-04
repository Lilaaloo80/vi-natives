---
ns: AUDIO
aliases: ["_TUNE_OVERRIDE_RADIO", "_TURN_OVERRIDE_RADIO_OFF"]
confidence: rage.tools r1-medium
---
## _TURN_LOCAL_PLAYER_RADIO_OFF

```c
// 0x40AAB1CCD2216464
void _TURN_LOCAL_PLAYER_RADIO_OFF(BOOL toggle);
```

## Parameters
* **toggle**:

## Research
```json
{
 "rva": "0x04BFA630",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Same category-8 radio message as CCF4 _TURN_PLAYER_RADIO_OFF, but uses only the direct emitter lookup (+4000/+0xfa8) without CCF4's vehicle fallback, the split 5B3F _GET_LOCAL_PLAYER_RADIO_IS_ON and 9204/9D27 use. Fits TurnEntityRadioOn<x<TurnPlayerRadioOff."
}
```
