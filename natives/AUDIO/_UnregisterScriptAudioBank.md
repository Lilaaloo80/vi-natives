---
ns: AUDIO
aliases: ["_UNREGISTER_SCRIPT_AUDIO_BANK_REQUEST", "_UNREGISTER_SCRIPT_AUDIO_REQUEST"]
confidence: rage.tools r3-medium
---
## _UNREGISTER_SCRIPT_AUDIO_BANK

```c
// 0xFE4F0E7CBEA7E1B1
void _UNREGISTER_SCRIPT_AUDIO_BANK(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BFA910",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Twin of 0x214E on list 147efe948: drops the entry refcount +0x20, at 1 unloads children and removes it; scripts release banks they registered. Noun aligned to _IS_SCRIPT_AUDIO_BANK_LOADED; UnregisterAudioScene<x<UnregisterScriptedAudioCallback."
}
```
