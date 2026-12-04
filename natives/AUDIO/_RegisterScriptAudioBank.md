---
ns: AUDIO
aliases: ["_REGISTER_SCRIPTED_DIALOGUE_BANK", "_REGISTER_SCRIPTED_AUDIO_BANK"]
confidence: rage.tools r3-medium
---
## _REGISTER_SCRIPT_AUDIO_BANK

```c
// 0x214EBCB20C3E758F
void _REGISTER_SCRIPT_AUDIO_BANK(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF7AF0",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Refcounts or adds a 0x28 entry for the bank hash in list 147efe948, loading its children; 0x4924 _IS_SCRIPT_AUDIO_BANK_LOADED polls it. Noun aligned to that getter and GTA V SCRIPT_AUDIO_BANK; RegisterAudioScene<x<RegisterScriptedAudioCallback."
}
```
