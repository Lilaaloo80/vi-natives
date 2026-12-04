---
ns: NETWORK
confidence: rage.tools exe-ghidra-medium
---
## _GET_POSIX_TIME_MS

```c
// 0x92024E199580110E
Any _GET_POSIX_TIME_MS();
```

## Return value

## Research
```json
{
 "rva": "0x04C13C10",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "No args -> 64-bit from the clock shared with GET_NETWORK_TIME/GET_CLOUD_TIME_AS_INT (14034c8c0, flag 0): cached wall clock refreshed every 60000 ms plus ticks; shared.cs stores it as long and subtracts stored timestamps."
}
```
