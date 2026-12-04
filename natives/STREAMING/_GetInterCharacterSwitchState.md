---
ns: STREAMING
aliases: ["_GET_MANAGED_PLAYER_SWITCH_STATE"]
confidence: rage.tools iter1-medium
---
## _GET_INTER_CHARACTER_SWITCH_STATE

```c
// 0xCED1E23992A1AA21
int _GET_INTER_CHARACTER_SWITCH_STATE();
```

## Return value

## Research
```json
{
 "rva": "0x0445E170",
 "calls": 21,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x0445E170->0x044849f0 returns int at 0x1476d4cac (type-4 switch mgr +0xac, not float GET_LODSCALE). gamemodes.story000.cs:67571 pairs with GET_PLAYER_SWITCH_TYPE()==4; motelmudclub.cs:4345 switches 1..7 swapping Lucia/Jason at 3. Sorts in GET_IDEAL..GET_NAME."
}
```
