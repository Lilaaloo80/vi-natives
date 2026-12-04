---
ns: STREAMING
confidence: rage.tools iter2-medium
---
## _STREAMING_PRESET_GET_CHARACTER_TEXTURE

```c
// 0x85F32F00ECA27047
Any _STREAMING_PRESET_GET_CHARACTER_TEXTURE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C17690",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "map 147666a28 keyed by _GET_PERSCHAR_NAME hash returns entry +0x70 once +0x80 is set (result of _STREAMING_PRESET_RENDER_CHARACTER's request path 14261d..); story000 binds it for player_jason/lucia; sorts PRESET_DOES_EXIST..RENDER_CHARACTER"
}
```
