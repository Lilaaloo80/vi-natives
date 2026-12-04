---
ns: MISC
aliases: ["GET_UTF8_CHARACTER_COUNT"]
confidence: rage.tools estimate low
---
## _GET_TYPED_HASH_KEY_2

```c
// 0x3B786C0D6288906E
Any _GET_TYPED_HASH_KEY_2(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E87FC0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: script string -> GET_HASH_KEY-family 64-bit hasher with namespace 2 (also used by _SC_INBOX_RETRIEVE_MESSAGE_ITEMS, _GET_GALLERY_PHOTO_TEXTURE_NAME). native.cs wrappers only. Sorts before _GET_TYPED_HASH_KEY_7/_8 (32-bit siblings)."
}
```
