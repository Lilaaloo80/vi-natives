---
ns: CAMERA
aliases: ["_CREATE_POSTFX_STACK"]
confidence: rage.tools estimate low
---
## _CREATE_PHOTO_MODE_CAMERA

```c
// 0x44231ADF1D912AB4
Any _CREATE_PHOTO_MODE_CAMERA();
```

## Return value

## Research
```json
{
 "rva": "0x03212A30",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0-arg factory of class 0xF965879F09E08C90; methods decode to DisableInput/GetCameraPosition (13 others unknown); one gamemodes class using it drives lights, postfx, spotlight angles, screenshots: photo mode guessed."
}
```
