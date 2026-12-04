---
ns: SOCIALCLUB
confidence: rage.tools iter1-medium
---
## _SC_INBOX_GET_TOTAL_NUM_MESSAGES

```c
// 0x6EDBDCC629CCFFFE
int _SC_INBOX_GET_TOTAL_NUM_MESSAGES(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C166D0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04C166D0->0x144c1c410 looks up feedHash record via 0x1432400b0 and returns u16 message count at +0x10; gamemodes.cs:52036 loops 0..count; fixed sig int(Hash); NOT promoted to official because GTA5/RDR3 SC_INBOX_GET_TOTAL_NUM_MESSAGES() is 0/1 cells vs GTA VI 1/1."
}
```
