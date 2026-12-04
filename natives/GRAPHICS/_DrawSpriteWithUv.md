---
ns: GRAPHICS
confidence: rage.tools exe-ghidra-medium
---
## _DRAW_SPRITE_WITH_UV

```c
// 0x8D4DB9B0A2CE7065
void _DRAW_SPRITE_WITH_UV(Any dict, Any texture, float x, float y, float width, float height, float heading, int red, int green, int blue, int alpha, float u1, float p12, float u2, float p14);
```

## Parameters
* **dict**:
* **texture**:
* **x**:
* **y**:
* **width**:
* **height**:
* **heading**:
* **red**:
* **green**:
* **blue**:
* **alpha**:
* **u1**:
* **p12**:
* **u2**:
* **p14**:

## Research
```json
{
 "rva": "0x03C07D40",
 "calls": 3,
 "arg_cells": 15,
 "return_cells": 0,
 "evidence": "1444f1730 checks the dictionary, 1444fb010 finds the texture, 143c34710 queues a sprite (centre rect, heading, rgba clamped to 255, uv pair); scripts pass 0.5,0.5,1,1,0,rgba,0,0,1,1 into render targets"
}
```
