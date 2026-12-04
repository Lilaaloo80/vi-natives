---
ns: TXD
aliases: ["_MARK_UI_ASSET_AS_NO_LONGER_NEEDED", "_MARK_SCRIPT_RESOURCE_AS_NO_LONGER_NEEDED"]
confidence: rage.tools iter2-medium
---
## _MARK_TEXTURE_DICTS_AS_NO_LONGER_NEEDED

```c
// 0x22A0B8AD97FCFB23
void _MARK_TEXTURE_DICTS_AS_NO_LONGER_NEEDED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C1270",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Looks the 64-bit key up in request set 0x149e24760 shared with _REQUEST_TEXTURE_DICTS_ASYNC, then script handler vfunc +0xa8 releases resource type 7; scripts pass the stored result of that request. After SET_STREAMED_TXD_AS_NO_LONGER_NEEDED"
}
```
