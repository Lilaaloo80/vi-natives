---
ns: MISC
aliases: ["_CLEAR_LAW_RESPONSE_OVERRIDE", "_CLEAR_MAP_ROUTE_LIST"]
confidence: rage.tools iter2-medium
---
## _CLEAR_LOCATION_SET

```c
// 0xD5D7B19505934E00
void _CLEAR_LOCATION_SET();
```

## Research
```json
{
 "rva": "0x03E83070",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Restores the active location-set pointer 0x1498f80b8 to its inline default 0x1498f80c0; _TRY_SET_ACTIVE_LOCATION_SET writes the same pointer and the location getters read it. Window CLEAR_ITEMSET..CLEAR_OVERRIDE_WEATHER forbids ACTIVE_."
}
```
