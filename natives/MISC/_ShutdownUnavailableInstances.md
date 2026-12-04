---
ns: MISC
aliases: ["_SIGNAL_GUID_RECORDS_CHANGED"]
confidence: rage.tools estimate low
---
## _SHUTDOWN_UNAVAILABLE_INSTANCES

```c
// 0x6333D8C15BF7E81A
void _SHUTDOWN_UNAVAILABLE_INSTANCES();
```

## Research
```json
{
 "rva": "0x04A95620",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: 0/0. Builds the condition context, walks pool 14a922ec8; for each instance with a content entry (unless +0x54 set or mode<2 and state 2) re-evaluates kind-0 conditions for mode 1 and releases (142b2da30) those failing or unconditioned."
}
```
