---
ns: GRAPHICS
aliases: ["_DRAW_SPRITE_FROM_HASHES_WITH_UV", "_DRAW_SPRITE_ARX_WITH_UV"]
confidence: rage.tools iter1-official
---
## DRAW_SPRITE_ARX_WITH_UV

```c
// 0x7EA9CE4910A25596
void DRAW_SPRITE_ARX_WITH_UV(Any dict, Any texture, float x, float y, float width, float height, float heading, int red, int green, int blue, int alpha, int p11, float u1, float p13, float u2, float p15);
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
* **p11**:
* **u1**:
* **p13**:
* **u2**:
* **p15**:

## Research
```json
{
 "rva": "0x03C07C20",
 "calls": 1,
 "arg_cells": 16,
 "return_cells": 0,
 "evidence": "0x03C07C20->0x03c34910->0x03c345d0 draws 16-arg UV sprite via 0x143c34710 with extra arg p11; called from arcade sprite-sheet renderer in 0x1B8BD131.cs:18883. Exact GTA5/Gen9 GRAPHICS::DRAW_SPRITE_ARX_WITH_UV (16/0) in DRAW_LIGHT_WITH_RANGE..ENABLE_ENTITYMASK win."
}
```
