---
ns: GRAPHICS
aliases: ["_CREATE_DYNAMIC_TEXTURE", "_ALLOCATE_DYNAMIC_TEXTURE"]
confidence: rage.tools iter2-medium
---
## _ALLOCATE_RENDER_TARGET

```c
// 0x1C97BB4B57671734
int _ALLOCATE_RENDER_TARGET(int p0, int p1, int p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x03C052D0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "(w,h,DXGI fmt 28/29)->id or -1: fills a texture descriptor in the 400-slot render-target pool (0x14765f6ac, also used by C98D); shared.cs passes 1024,1024,29 then hands the id to _UPDATE_RENDER_TARGET_ON_ENTITY. Adjust..<NAME<Allow"
}
```
