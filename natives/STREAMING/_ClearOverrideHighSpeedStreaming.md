---
ns: STREAMING
aliases: ["_CLEAR_PARTNER_AI_OVERRIDE", "_CLEAR_HIGH_SPEED_STREAMING_OVERRIDE"]
confidence: rage.tools estimate low
---
## _CLEAR_OVERRIDE_HIGH_SPEED_STREAMING

```c
// 0x3DFFFD21CFF3EA1E
void _CLEAR_OVERRIDE_HIGH_SPEED_STREAMING();
```

## Research
```json
{
 "rva": "0x03CCE2F0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: exact clear twin of 0x03E1 (_SET_OVERRIDE_HIGH_SPEED_STREAMING): zeroes value 0x1492dfb70 and override 0x1492dfb71 read by 14510c590. Noun shared with twin and guessed; sorts _CLEAR_FOLLOW_PED_CAM_VIEW_MODE < x < _CLEAR_OWNED_*."
}
```
