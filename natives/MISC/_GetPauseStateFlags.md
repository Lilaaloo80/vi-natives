---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_PAUSE_STATE_FLAGS

```c
// 0x720E1FEEB8C2F549
int _GET_PAUSE_STATE_FLAGS();
```

## Return value

## Research
```json
{
 "rva": "0x03E86BE0",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: () -> byte mask: bit1 = byte 14abbe2e0, bits2+ = byte 14abbe2e1<<2, OR a shared bool, 0x80 from a check on 14a02d000; scriptbase tests (v&3). Meaning of the bits unread; noun kept from prior readings, window GET_OUTFIT_TAG_HASHES..GET_PED."
}
```
