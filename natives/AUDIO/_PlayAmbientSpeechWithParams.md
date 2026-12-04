---
ns: AUDIO
aliases: ["_PLAY_AMBIENT_SPEECH_REQUEST"]
confidence: rage.tools exe-ghidra-medium
---
## _PLAY_AMBIENT_SPEECH_WITH_PARAMS

```c
// 0xEF211A4EE7D4075D
BOOL _PLAY_AMBIENT_SPEECH_WITH_PARAMS(Any* speechParams, BOOL p1);
```

## Parameters
* **speechParams**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF2D80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Copies a speech-params struct with the builders PLAY_PED_AMBIENT_SPEECH_NATIVE uses and submits it to the speech manager, returning success; script fills a struct with line/voice hashes and calls it once."
}
```
