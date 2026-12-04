---
ns: AUDIO
aliases: ["_GET_DEFAULT_RADIO_STATION_FOR_VEHICLE"]
confidence: rage.tools iter1-medium
---
## _GET_DISPATCH_DESCRIPTION_FOR_VEHICLE

```c
// 0xBAA8C2B9A8A70C35
Hash _GET_DISPATCH_DESCRIPTION_FOR_VEHICLE(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF3EC0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04BF3EC0/0x04C089E0 (2/1): resolves vehicle, builds police-dispatch vehicle description via 0x14037d980/0x14037e810 (taxi/ambulance, shared with _QUEUE_LAW_REPORT_*), returns hash via 0x142464850; fits GetD..GetDriverSeatIndex, not horn."
}
```
