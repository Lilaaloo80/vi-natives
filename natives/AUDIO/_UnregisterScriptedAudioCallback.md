---
ns: AUDIO
aliases: ["_UNSUBSCRIBE_SCRIPT_AUDIO_BANK_CALLBACK", "_UNSUBSCRIBE_SCRIPT_AUDIO_CALLBACK"]
confidence: rage.tools estimate low
---
## _UNREGISTER_SCRIPTED_AUDIO_CALLBACK

```c
// 0x3C7EE4BEEE8AD7EC
void _UNREGISTER_SCRIPTED_AUDIO_CALLBACK(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BFA960",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: queues removal of the delegate on the script thread (1459a3f80, callback 144bfaef0); scripts pass the delegate given to 0207. Unsubscribe* would sort after UNREGISTER_SPEECH..., so Unregister keeps exec order."
}
```
