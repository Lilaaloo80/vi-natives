---
ns: DEBUG
aliases: ["_0x32BABBB5B1BD35A4"]
confidence: rage.tools estimate low
---
## _FLUSH_DEBUG_OUTPUT

```c
// 0x32BABBB5B1BD35A4
void _FLUSH_DEBUG_OUTPUT();
```

## Research
```json
{
 "rva": "0x03CCFB50",
 "calls": 0,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: () under the print lock calls 1451c4230 on the debug print stream 0x147450d20: frees buffer, zeroes lengths, closes its file handle (vtable+0x88). Window Count..Printfloat rules out CLOSE_*; noun guessed."
}
```
