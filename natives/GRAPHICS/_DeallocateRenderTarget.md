---
ns: GRAPHICS
aliases: ["_0xB349B42239365CDF", "_DELETE_AMBIENT_CONTEXT"]
confidence: rage.tools iter2-medium
---
## _DEALLOCATE_RENDER_TARGET

```c
// 0xB349B42239365CDF
void _DEALLOCATE_RENDER_TARGET(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C06EF0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Twin of 0x1C97: looks the id up in render-target map 0x147661208 (0x88-byte entries) and tears it down; shared.cs wrapper beside the 1C97 wrappers calls it when id != -1 then sets -1. DeactivateGoalContext<Dealloc<DeleteCarriable"
}
```
