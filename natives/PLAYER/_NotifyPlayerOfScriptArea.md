---
ns: PLAYER
aliases: ["_OVERRIDE_CONTROL_SCHEME_FOR_PLAYER"]
confidence: rage.tools estimate low
---
## _NOTIFY_PLAYER_OF_SCRIPT_AREA

```c
// 0xEE600F22A0657B1F
void _NOTIFY_PLAYER_OF_SCRIPT_AREA(Player p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04504150",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: if player info +0x16bc bit 0x40, walks system 0x37 objects; one whose area ext 0x37 id list holds the arg gets +0xd1=1 and player +0x16bc|=0x80. Scripts pass an area after _GET_SCRIPT_AREA_POSITION. Window NOTIFY_LOCAL..OVERRIDE_FOCUS"
}
```
