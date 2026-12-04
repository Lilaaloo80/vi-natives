---
ns: HUD
aliases: ["_SET_UI_WANTED_COLOUR"]
confidence: rage.tools estimate low
---
## _SET_UI_STATE_COLOUR

```c
// 0x971B9E922E84EFBD
void _SET_UI_STATE_COLOUR(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF9650",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores the hash at 14ab73228+0x312c beside BCE5 (+0x3128) and A620 (+0x311c); shared.cs passes Hash(gray/white/red) from the wanted state. SetUiStateColour < SetUiState, window SET_TRANSPORT_CONFIG_FLAG..SKIP_RADIO_FORWARD"
}
```
