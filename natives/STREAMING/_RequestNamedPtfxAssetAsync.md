---
ns: STREAMING
confidence: rage.tools iter1-high
---
## _REQUEST_NAMED_PTFX_ASSET_ASYNC

```c
// 0x7C6958A17E7DE0FA
Any _REQUEST_NAMED_PTFX_ASSET_ASYNC(Hash p0, Any p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044610B0",
 "calls": 18,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044610B0->0x044818e0 looks up ptfx hash in 0x147bbaa18 (shares 0x1429e8800 with sync REQUEST_NAMED_PTFX_ASSET at 0x04469F80) and returns async Task (3/1). 0xB72410B4.cs:840 awaits Hash(\"scr_ie\") before USE_PARTICLE_FX_ASSET; sorts cleanly in REQUEST_MODEL..SCRIPT_THREAD."
}
```
