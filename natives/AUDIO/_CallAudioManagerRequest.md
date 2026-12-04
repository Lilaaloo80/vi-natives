---
ns: AUDIO
aliases: ["_AUDIO_STOP_ALL_SCENES", "_CANCEL_ALL_AUDIO_SCENES"]
confidence: rage.tools estimate low
---
## _CALL_AUDIO_MANAGER_REQUEST

```c
// 0x6ECB2086C9366752
void _CALL_AUDIO_MANAGER_REQUEST();
```

## Research
```json
{
 "rva": "0x04BF2620",
 "calls": 13,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: only sets one-shot byte +0x977 on radio/audio manager 14ab5cdf8 (+0x978 is _UNLOCK_RADIO_STATION's); called at mission transitions after stopping sounds. Must sort before CanCreateAnimScene, so not Cancel*. Noun unread."
}
```
