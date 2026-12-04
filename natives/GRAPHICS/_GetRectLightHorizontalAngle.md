---
ns: GRAPHICS
confidence: rage.tools estimate low
---
## _GET_RECT_LIGHT_HORIZONTAL_ANGLE

```c
// 0xEF7E0783BE5A240B
float _GET_RECT_LIGHT_HORIZONTAL_ANGLE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045016F0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: light record float +0x68 * deg-to-rad; gamemodes shows it in degrees only for light type 3. Field is set by 0x68AB (labelled POSITIONED_LIGHT_MAX_PITCH). Exec order fixes GetRe[a-l]; axis guessed."
}
```
