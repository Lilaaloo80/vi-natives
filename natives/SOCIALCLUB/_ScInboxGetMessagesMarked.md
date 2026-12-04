---
ns: SOCIALCLUB
aliases: ["_SC_INBOX_GET_HAS_NEW_MESSAGES", "_SC_INBOX_ARE_MESSAGES_MARKED"]
confidence: rage.tools iter2-medium
---
## _SC_INBOX_GET_MESSAGES_MARKED

```c
// 0x0C0E746EFC703F7D
BOOL _SC_INBOX_GET_MESSAGES_MARKED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C16610",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Returns byte +0x58 of the feed record (0 if missing): set to 1 by _SC_INBOX_MARK_MESSAGES, cleared by _SC_INBOX_CLEAR_NEW_MESSAGES. Sorts between ClearNewMessages and GetStatus (old label ARE_ broke that order)."
}
```
