---
ns: NETWORK
aliases: ["_DOWNLOAD_ONLINE_CATALOGUE"]
confidence: rage.tools estimate low
---
## _DOWNLOAD_LIST_OF_ONLINE_ITEMS

```c
// 0x942DD628601D9452
void _DOWNLOAD_LIST_OF_ONLINE_ITEMS();
```

## Research
```json
{
 "rva": "0x04C12FE0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: online manager 0x14aae3b68 slot 2 (+0x20+2*0xf00): unless busy sets +0x2dcb and requests a refresh (143241e40 mode 3); 0x2721 reads the same slot. gamemodes calls it for feed 0xF10E895C beside _REFRESH_COMMERCE_SETTINGS."
}
```
