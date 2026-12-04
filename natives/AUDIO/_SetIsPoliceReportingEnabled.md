---
ns: AUDIO
aliases: ["_SET_IS_LAW_REPORTING_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_IS_POLICE_REPORTING_ENABLED

```c
// 0x363CA2A4A1B8B6E3
void _SET_IS_POLICE_REPORTING_ENABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF8C40",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf: stores the bool in byte 0x14a9fbdd1, read by the law report code _NOTIFY_PLAYER_ARRESTED runs (1410a9b80); scripts pass 1 at robbery setup, 0 once. Matches CANCEL_ALL_POLICE_REPORTS noun; DisablePedPainAudio<x<SetIsScriptedSpeech."
}
```
