---
ns: MISC
aliases: ["_SET_QUEUED_STATE_CLEARED"]
confidence: rage.tools estimate low
---
## _SET_PED_TRANSITION_DEEPLINK_CONSUMED

```c
// 0x160F24D0D535E0F7
void _SET_PED_TRANSITION_DEEPLINK_CONSUMED();
```

## Research
```json
{
 "rva": "0x03CD8820",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: 143cdce00 is _RELEASE_DEEPLINK(true) without the arg: frees the current record of singleton 147bb4f18, clears +0x10, promotes the pending one; scripts call it when a state is 5, then clear awaiting. PED word forced by the SetPed window."
}
```
