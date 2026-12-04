---
ns: AUDIO
aliases: ["_REGISTER_SCRIPTED_DIALOGUE_CALLBACK"]
confidence: rage.tools estimate low
---
## _REGISTER_SCRIPTED_AUDIO_CALLBACK

```c
// 0x0207ADBAA8BE3B91
void _REGISTER_SCRIPTED_AUDIO_CALLBACK(Any* p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF7B40",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: queues a 0x20-byte command (kind 0) with the hash and script id on list 147efe954 unless flag 147eff158; used with _REGISTER_SCRIPTED_AUDIO_BANK, contexts fasttravel/entityinteraction; 3C7E removes the delegate."
}
```
