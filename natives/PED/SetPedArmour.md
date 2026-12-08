---
ns: PED
confidence: rage.tools model-verified-medium
---
## SET_PED_ARMOUR

```c
// 0x344739AAF8F29535
void SET_PED_ARMOUR(Ped ped, int seconds);
```

This native does not set an armour amount. The game code does not support the name.

The handler (0x144BD7A70) calls 0x144BE2430, which takes the ped's component 0x3E. For a value above 0 it stores an end time in +0x10: the game clock plus the value times 1000. An end time that is already later stays. For 0 or less it sets the byte at +0x14 and stores no end time. So the value is a duration in seconds, and -1 means no end. What the timer controls is not known.

Shipped scripts call it on guards and other peds that are not the player, with -1 or 60. No call passes an armour amount.

To give a ped armour, use `_SET_PED_ARMOUR_TYPE` and `_SET_PED_ARMOUR_ZONE_HEALTH`.

## Parameters
* **ped**: The ped.
* **seconds**: A duration in seconds. 0 or less sets a flag in place of an end time.

## Research
```json
{
 "rva": "0x04BD7A70",
 "calls": 40,
 "arg_cells": 3,
 "return_cells": 0
}
```
