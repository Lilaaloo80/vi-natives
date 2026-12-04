---
ns: AUDIO
confidence: rage.tools iter1-medium
---
## _IS_SPEECH_UPDATED_THIS_FRAME_FOR_PED

```c
// 0xA4426235FB123C00
BOOL _IS_SPEECH_UPDATED_THIS_FRAME_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF6AB0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04BF6AB0/0x04C062E0 (2/1): resolves ped (not vehicle, ruling out IS_VEHICLE_AUDIBLY_DAMAGED), gets ped speech component and checks (frameCounter 0x14abbef44 - comp+0x90) < 2; 0xCEACCD56.cs checks after scripted ambient speech status==3."
}
```
