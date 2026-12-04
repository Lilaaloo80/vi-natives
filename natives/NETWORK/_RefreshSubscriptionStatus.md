---
ns: NETWORK
aliases: ["_REFRESH_COMMERCE_SETTINGS"]
confidence: rage.tools estimate low
---
## _REFRESH_SUBSCRIPTION_STATUS

```c
// 0x9C14A58ACAFF1F22
void _REFRESH_SUBSCRIPTION_STATUS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C16160",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: creates the online manager 0x14AAD5E08 object if absent; true rebuilds its +0x288 string and requests (online only), false re-requests when stale; called with a tunable bool after _SC_INBOX_MAYBE_REFRESH(0xF10E895C); pairs with 0x895D"
}
```
