---
ns: MISC
confidence: rage.tools iter2-medium
---
## _REQUEST_ENVIRONMENT_PRESET

```c
// 0x5F1FCCF0AE7A57DB
BOOL _REQUEST_ENVIRONMENT_PRESET(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8F440",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Inserts the hash for the current script thread into singleton 0x14856e340's map; twin of _RELEASE_ENVIRONMENT_PRESET (0x3CFD, same map) and polled by 0x53E6; called at setup beside TEXT_BLOCK_REQUEST. Window REPORT_POLICE..RESET_PLAYER_ARREST"
}
```
