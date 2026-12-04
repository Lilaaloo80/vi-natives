---
ns: PATH
aliases: ["_0x8DF6C5F2C685DE34", "_GET_VALUE_OF_PHOTO_SETTING"]
confidence: rage.tools iter2-high
---
## _GET_VALUE_OF_GPS_SETTING

```c
// 0x8DF6C5F2C685DE34
int _GET_VALUE_OF_GPS_SETTING(int index);
```

## Parameters
* **index**:

## Return value

## Research
```json
{
 "rva": "0x03C0CC30",
 "calls": 0,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "143c2db60 takes the GPS manager (140936f40/147bc7e88): index 0 returns override +4 if flag +0 else config +0x340, index 1 override +0xc if flag +8 else +0x58; exact getter of _SET_VALUE_OF_GPS_SETTING (writes {1,v} at +0/+8). Window ok."
}
```
